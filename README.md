```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>COOKING MATH ADVENTURE: PETUALANGAN MEMASAK</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    /* Pengaturan font utama & judul bernuansa ceria */
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: #FFFBEB;
      color: #1F2937;
      overflow-x: hidden;
    }

    h1, h2, h3, .font-display {
      font-family: 'Fredoka', sans-serif;
    }

    /* Efek pola dapur lembut pada latar belakang */
    .kitchen-bg {
      background-color: #FFFBEB;
      background-image:
        radial-gradient(circle at 12% 18%, rgba(251, 146, 60, 0.14) 0%, transparent 28%),
        radial-gradient(circle at 88% 15%, rgba(239, 68, 68, 0.12) 0%, transparent 26%),
        radial-gradient(circle at 80% 85%, rgba(16, 185, 129, 0.13) 0%, transparent 30%),
        linear-gradient(90deg, rgba(245, 158, 11, 0.05) 1px, transparent 1px),
        linear-gradient(rgba(245, 158, 11, 0.05) 1px, transparent 1px);
      background-size: auto, auto, auto, 32px 32px, 32px 32px;
    }

    /* Tombol bergaya game ceria dengan efek tekan */
    .btn-game {
      transition: transform 0.15s ease, box-shadow 0.15s ease, filter 0.15s ease;
    }
    .btn-game:hover:not(:disabled) {
      transform: translateY(-2px);
      filter: brightness(1.03);
    }
    .btn-game:active:not(:disabled) {
      transform: translateY(3px);
    }

    /* Animasi melayang untuk ilustrasi dapur */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-8px) rotate(1.5deg); }
    }
    .animate-float {
      animation: floatSlow 3.6s ease-in-out infinite;
    }

    /* Animasi pop saat jawaban benar atau naik level */
    @keyframes popCelebration {
      0% { transform: scale(0.75); opacity: 0; }
      60% { transform: scale(1.08); opacity: 1; }
      100% { transform: scale(1); opacity: 1; }
    }
    .animate-pop {
      animation: popCelebration 0.42s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* Animasi goyang ringan untuk umpan balik */
    @keyframes wiggle {
      0%, 100% { transform: rotate(0deg); }
      25% { transform: rotate(-4deg); }
      75% { transform: rotate(4deg); }
    }
    .animate-wiggle {
      animation: wiggle 0.35s ease-in-out;
    }

    /* Gaya cetak laporan hasil & refleksi */
    @media print {
      body {
        background: #ffffff !important;
        color: #111827 !important;
      }
      .no-print {
        display: none !important;
      }
      .print-card {
        box-shadow: none !important;
        border: 2px solid #D97706 !important;
      }
    }
  </style>
</head>
<body class="kitchen-bg min-h-screen flex flex-col">

  <!-- Notifikasi Toast / Message Box (tanpa alert bawaan browser) -->
  <div id="toastContainer" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- Modal Animasi Naik Level & Perayaan -->
  <div id="levelUpModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 text-center border-4 border-amber-400 shadow-2xl animate-pop">
      <div class="text-6xl mb-3">🎉👨‍🍳⭐</div>
      <span class="inline-block bg-amber-100 text-amber-800 font-bold text-xs uppercase tracking-wider px-3 py-1 rounded-full mb-2">
        Level Terbuka!
      </span>
      <h3 id="levelUpTitle" class="font-display text-2xl sm:text-3xl font-bold text-gray-900 mb-2">
        Naik ke Level Berikutnya!
      </h3>
      <p id="levelUpDesc" class="text-gray-600 text-sm sm:text-base mb-6">
        Kerja bagus Chef! Misi memasak baru siap ditaklukkan dengan analisis data dan peluang.
      </p>
      <button onclick="closeLevelUpModal()" class="btn-game w-full py-3.5 px-6 rounded-2xl bg-gradient-to-b from-amber-400 to-orange-500 text-white font-bold text-base shadow-[0_5px_0_#C2410C]">
        Lanjutkan Petualangan 🚀
      </button>
    </div>
  </div>

  <!-- Navbar Atas (Muncul setelah mulai bermain) -->
  <header id="topNavbar" class="hidden no-print sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b-2 border-amber-200 shadow-sm">
    <div class="max-w-6xl mx-auto px-3 sm:px-6 py-2.5 flex flex-wrap items-center justify-between gap-2">
      <!-- Identitas Brand & Koki -->
      <button onclick="navigateTo('menu')" class="flex items-center gap-2.5 text-left group">
        <span class="w-10 h-10 rounded-2xl bg-gradient-to-br from-amber-400 to-orange-500 flex items-center justify-center text-2xl shadow-sm group-hover:scale-105 transition">
          🍳
        </span>
        <div>
          <div class="font-display font-bold text-sm sm:text-base text-orange-600 leading-tight">
            COOKING MATH ADVENTURE
          </div>
          <div id="headerStudentBadge" class="text-xs text-gray-600 font-medium truncate max-w-[180px] sm:max-w-xs">
            Chef • Kelas
          </div>
        </div>
      </button>

      <!-- Navigasi Utama -->
      <nav class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto py-1">
        <button onclick="navigateTo('menu')" id="nav-menu" class="nav-pill px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-amber-100 text-amber-900 hover:bg-amber-200 transition whitespace-nowrap">
          🏠 Menu Level
        </button>
        <button onclick="navigateTo('materi')" id="nav-materi" class="nav-pill px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-emerald-100 text-emerald-900 hover:bg-emerald-200 transition whitespace-nowrap">
          📖 Materi
        </button>
        <button onclick="navigateTo('pg')" id="nav-pg" class="nav-pill px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-orange-100 text-orange-900 hover:bg-orange-200 transition whitespace-nowrap">
          📝 PG (20)
        </button>
        <button onclick="navigateTo('essay')" id="nav-essay" class="nav-pill px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-sky-100 text-sky-900 hover:bg-sky-200 transition whitespace-nowrap">
          ✍️ Essay (10)
        </button>
        <button onclick="navigateTo('refleksi')" id="nav-refleksi" class="nav-pill px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-purple-100 text-purple-900 hover:bg-purple-200 transition whitespace-nowrap">
          💭 Refleksi
        </button>
        <button onclick="navigateTo('hasil')" id="nav-hasil" class="nav-pill px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-rose-100 text-rose-900 hover:bg-rose-200 transition whitespace-nowrap">
          🏆 Hasil
        </button>
      </nav>
    </div>
  </header>

  <!-- Kontainer Utama Aplikasi -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

    <!-- =========================================================
         1. HALAMAN PEMBUKA & FORM IDENTITAS PESERTA DIDIK
         ========================================================= -->
    <section id="screen-intro" class="space-y-8">
      <!-- Hero Banner Dapur Ceria -->
      <div class="bg-white rounded-3xl border-4 border-amber-300 shadow-[0_10px_0_#FDE68A] p-6 sm:p-10 relative overflow-hidden">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
          <div class="lg:col-span-7 space-y-4 text-center lg:text-left">
            <div class="inline-flex items-center gap-2 bg-orange-100 text-orange-800 font-bold text-xs sm:text-sm px-4 py-1.5 rounded-full border border-orange-200">
              <span>🍽️</span>
              <span>Game Edukasi Matematika • Analisis Data & Peluang</span>
            </div>
            <h1 class="font-display text-3xl sm:text-5xl font-bold text-gray-900 leading-tight">
              COOKING MATH ADVENTURE:
              <span class="block text-transparent bg-clip-text bg-gradient-to-r from-orange-500 via-red-500 to-amber-500">
                PETUALANGAN MEMASAK
              </span>
            </h1>
            <p class="text-gray-600 text-sm sm:text-base leading-relaxed max-w-2xl mx-auto lg:mx-0">
              Jadilah <strong>Chef Matematika</strong> di restoran paling sibuk! Kumpulkan data pesanan pelanggan, baca diagram menu, hitung rata-rata bahan &amp; peluang resep rahasia, lalu raih gelar <strong>Master Chef Matematika</strong>!
            </p>

            <!-- Ringkasan 6 Tujuan Pembelajaran -->
            <div class="pt-2 flex flex-wrap justify-center lg:justify-start gap-2 text-xs font-semibold text-gray-700">
              <span class="bg-amber-50 border border-amber-200 px-3 py-1.5 rounded-xl">📊 Kumpul Data</span>
              <span class="bg-emerald-50 border border-emerald-200 px-3 py-1.5 rounded-xl">📈 Tabel &amp; Diagram</span>
              <span class="bg-sky-50 border border-sky-200 px-3 py-1.5 rounded-xl">🔍 Tafsir &amp; Kesimpulan</span>
              <span class="bg-orange-50 border border-orange-200 px-3 py-1.5 rounded-xl">⚖️ Mean, Median, Modus</span>
              <span class="bg-purple-50 border border-purple-200 px-3 py-1.5 rounded-xl">🎲 Peluang Resep</span>
              <span class="bg-rose-50 border border-rose-200 px-3 py-1.5 rounded-xl">🍽️ Aplikasi Nyata</span>
            </div>
          </div>

          <!-- Ilustrasi Dapur Interaktif (Koki, Kompor, Panci, Makanan, Buah, Sayuran, Peralatan) -->
          <div class="lg:col-span-5">
            <div class="bg-gradient-to-b from-sky-100 via-amber-50 to-orange-100 rounded-3xl p-5 sm:p-6 border-2 border-amber-200 shadow-inner relative">
              <div class="flex items-center justify-around text-4xl sm:text-5xl mb-3">
                <span class="animate-float" title="Koki">👨‍🍳</span>
                <span class="animate-float" style="animation-delay:0.5s" title="Buah Segar">🍓🍋🍉</span>
                <span class="animate-float" style="animation-delay:1s" title="Sayuran">🥦🥕🍅</span>
              </div>

              <!-- Kompor, Panci, Makanan & Peralatan Memasak -->
              <div class="bg-white/90 rounded-2xl p-4 border-2 border-amber-300 shadow-sm text-center">
                <div class="flex items-end justify-center gap-3 text-4xl sm:text-5xl mb-2">
                  <span title="Spatula">🥄</span>
                  <span class="relative inline-block" title="Panci Masak">
                    🍲
                    <span class="absolute -top-3 right-0 text-base animate-bounce">✨</span>
                  </span>
                  <span title="Pizza & Hidangan">🍕🥗</span>
                </div>
                <div class="bg-gray-800 text-amber-300 rounded-xl py-2 px-3 flex items-center justify-around text-xl sm:text-2xl shadow-md">
                  <span title="Tungku Kompor 1">🔥</span>
                  <span title="Wajan & Panci">🍳</span>
                  <span title="Tungku Kompor 2">🔥</span>
                  <span title="Peralatan Dapur">🔪🥣</span>
                </div>
                <p class="text-xs font-bold text-orange-700 mt-2.5">
                  Dapur Restoran Siap • Kumpulkan Bintang &amp; Buka 5 Level!
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Petunjuk Permainan & Form Identitas Peserta Didik -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- Petunjuk Permainan -->
        <div class="lg:col-span-6 bg-white rounded-3xl border-2 border-emerald-200 p-6 sm:p-7 shadow-sm space-y-4">
          <div class="flex items-center gap-3">
            <span class="w-11 h-11 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center text-2xl font-bold">
              📋
            </span>
            <div>
              <h2 class="font-display text-xl sm:text-2xl font-bold text-gray-900">Petunjuk Permainan</h2>
              <p class="text-xs sm:text-sm text-gray-500">Baca langkah seru sebelum menyalakan kompor!</p>
            </div>
          </div>

          <ul class="space-y-3 text-sm text-gray-700">
            <li class="flex items-start gap-3 bg-emerald-50/70 p-3 rounded-2xl">
              <span class="font-bold text-emerald-700 bg-emerald-200 w-6 h-6 rounded-full flex items-center justify-center text-xs shrink-0 mt-0.5">1</span>
              <span>Isi <strong>Nama Lengkap</strong> dan <strong>Kelas</strong> pada formulir di samping. Progres otomatis tersimpan di browser (<em>localStorage</em>).</span>
            </li>
            <li class="flex items-start gap-3 bg-amber-50/70 p-3 rounded-2xl">
              <span class="font-bold text-amber-800 bg-amber-200 w-6 h-6 rounded-full flex items-center justify-center text-xs shrink-0 mt-0.5">2</span>
              <span>Pelajari <strong>Materi Dapur</strong> (tabel, diagram batang interaktif, mean, median, modus, dan peluang) lalu taklukkan <strong>5 Level Misi Memasak</strong>.</span>
            </li>
            <li class="flex items-start gap-3 bg-orange-50/70 p-3 rounded-2xl">
              <span class="font-bold text-orange-800 bg-orange-200 w-6 h-6 rounded-full flex items-center justify-center text-xs shrink-0 mt-0.5">3</span>
              <span>Kerjakan <strong>20 Soal Pilihan Ganda</strong> (2 poin/soal = maks 40 poin) dan <strong>10 Soal Essay</strong> (6 poin/soal = maks 60 poin) dengan rubrik penilaian 0–2 poin per aspek.</span>
            </li>
            <li class="flex items-start gap-3 bg-purple-50/70 p-3 rounded-2xl">
              <span class="font-bold text-purple-800 bg-purple-200 w-6 h-6 rounded-full flex items-center justify-center text-xs shrink-0 mt-0.5">4</span>
              <span>Lengkapi <strong>12 Pertanyaan Refleksi</strong> dan lihat <strong>Nilai Akhir &amp; Predikat Chef</strong>, lalu cetak atau unduh laporanmu!</span>
            </li>
          </ul>
        </div>

        <!-- Form Identitas Peserta Didik -->
        <div class="lg:col-span-6 bg-white rounded-3xl border-4 border-orange-300 p-6 sm:p-7 shadow-[0_8px_0_#FED7AA] flex flex-col justify-between">
          <div class="space-y-5">
            <div class="flex items-center gap-3">
              <span class="w-11 h-11 rounded-2xl bg-orange-100 text-orange-700 flex items-center justify-center text-2xl font-bold">
                🪪
              </span>
              <div>
                <h2 class="font-display text-xl sm:text-2xl font-bold text-gray-900">Identitas Peserta Didik</h2>
                <p class="text-xs sm:text-sm text-gray-500">Siapkan apron koki dan catat namamu di papan dapur</p>
              </div>
            </div>

            <form id="identityForm" onsubmit="handleStartGame(event)" class="space-y-4">
              <div>
                <label for="studentName" class="block text-sm font-bold text-gray-800 mb-1.5">
                  Nama Lengkap Peserta Didik <span class="text-red-500">*</span>
                </label>
                <input
                  type="text"
                  id="studentName"
                  required
                  placeholder="Contoh: Nadira Putri Ramadhani"
                  class="w-full px-4 py-3 rounded-2xl border-2 border-amber-200 focus:border-orange-500 focus:ring-4 focus:ring-orange-100 outline-none text-sm sm:text-base font-medium transition"
                />
              </div>

              <div>
                <label for="studentClass" class="block text-sm font-bold text-gray-800 mb-1.5">
                  Kelas <span class="text-red-500">*</span>
                </label>
                <input
                  type="text"
                  id="studentClass"
                  required
                  placeholder="Contoh: VIII-A atau IX B"
                  class="w-full px-4 py-3 rounded-2xl border-2 border-amber-200 focus:border-orange-500 focus:ring-4 focus:ring-orange-100 outline-none text-sm sm:text-base font-medium transition"
                />
              </div>

              <!-- Info jika ada progres tersimpan -->
              <div id="savedProgressNotice" class="hidden bg-amber-50 border border-amber-300 rounded-2xl p-3 text-xs text-amber-900 flex items-center justify-between gap-2">
                <span>💾 Ditemukan progres tersimpan sebelumnya.</span>
                <button type="button" onclick="resetAllProgress()" class="underline font-bold text-red-600 hover:text-red-700">
                  Reset Data
                </button>
              </div>

              <button
                type="submit"
                class="btn-game w-full py-4 px-6 rounded-2xl bg-gradient-to-b from-orange-400 to-red-500 text-white font-display font-bold text-lg sm:text-xl shadow-[0_6px_0_#991B1B] flex items-center justify-center gap-2 cursor-pointer"
              >
                <span>Mulai Bermain</span>
                <span>🍳🔥</span>
              </button>
            </form>
          </div>

          <p class="text-xs text-gray-400 text-center mt-4">
            Skor Maksimal: 100 Poin (PG 40 + Essay 60) • Predikat Master Chef: 90–100
          </p>
        </div>
      </div>
    </section>

    <!-- =========================================================
         2. MENU UTAMA DENGAN 5 LEVEL PERMAINAN MISI MEMASAK
         ========================================================= -->
    <section id="screen-menu" class="hidden space-y-6">
      <!-- Ringkasan Status Chef -->
      <div class="bg-white rounded-3xl border-2 border-amber-200 p-5 sm:p-6 shadow-sm flex flex-col md:flex-row md:items-center md:justify-between gap-4">
        <div class="flex items-center gap-4">
          <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-amber-300 to-orange-500 flex items-center justify-center text-3xl shadow">
            👨‍🍳
          </div>
          <div>
            <h2 id="menuWelcomeTitle" class="font-display text-xl sm:text-2xl font-bold text-gray-900">
              Halo, Chef!
            </h2>
            <p id="menuStudentInfo" class="text-xs sm:text-sm text-gray-600 font-medium">
              Kelas • Total Bintang: ⭐ 0 / 15
            </p>
          </div>
        </div>

        <div class="grid grid-cols-3 gap-2 sm:gap-3 text-center">
          <div class="bg-orange-50 border border-orange-200 rounded-2xl px-3 py-2">
            <div id="menuPgScore" class="font-display font-bold text-lg sm:text-xl text-orange-600">0/40</div>
            <div class="text-[11px] font-semibold text-gray-600">Skor PG</div>
          </div>
          <div class="bg-sky-50 border border-sky-200 rounded-2xl px-3 py-2">
            <div id="menuEssayScore" class="font-display font-bold text-lg sm:text-xl text-sky-600">0/60</div>
            <div class="text-[11px] font-semibold text-gray-600">Skor Essay</div>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-2xl px-3 py-2">
            <div id="menuTotalScore" class="font-display font-bold text-lg sm:text-xl text-emerald-600">0/100</div>
            <div class="text-[11px] font-semibold text-gray-600">Total Nilai</div>
          </div>
        </div>
      </div>

      <!-- Judul Bagian Level -->
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
        <div>
          <h3 class="font-display text-2xl sm:text-3xl font-bold text-gray-900">
            🍳 Peta 5 Level Misi Memasak
          </h3>
          <p class="text-sm text-gray-600">
            Selesaikan misi tiap level untuk mengumpulkan bintang (maks. 3 bintang per level) dan membuka level berikutnya!
          </p>
        </div>
        <button onclick="navigateTo('materi')" class="btn-game self-start sm:self-auto px-4 py-2.5 rounded-2xl bg-emerald-500 text-white font-bold text-sm shadow-[0_4px_0_#047857]">
          📖 Pelajari Materi Dulu
        </button>
      </div>

      <!-- Grid 5 Level -->
      <div id="levelsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>

      <!-- Akses Cepat Latihan & Refleksi -->
      <div class="bg-gradient-to-r from-amber-100 via-orange-100 to-rose-100 rounded-3xl border-2 border-amber-300 p-5 sm:p-6 flex flex-col sm:flex-row items-center justify-between gap-4">
        <div class="space-y-1 text-center sm:text-left">
          <h4 class="font-display text-lg sm:text-xl font-bold text-gray-900">
            Siap Menguji Kemampuan Lengkap?
          </h4>
          <p class="text-xs sm:text-sm text-gray-700">
            Kerjakan seluruh 20 soal Pilihan Ganda, 10 soal Essay, dan 12 Refleksi untuk melihat Predikat Chef-mu.
          </p>
        </div>
        <div class="flex flex-wrap justify-center gap-2.5">
          <button onclick="navigateTo('pg')" class="btn-game px-4 py-2.5 rounded-2xl bg-orange-500 text-white font-bold text-sm shadow-[0_4px_0_#C2410C]">
            Mulai PG (20)
          </button>
          <button onclick="navigateTo('essay')" class="btn-game px-4 py-2.5 rounded-2xl bg-sky-500 text-white font-bold text-sm shadow-[0_4px_0_#0369A1]">
            Mulai Essay (10)
          </button>
          <button onclick="navigateTo('hasil')" class="btn-game px-4 py-2.5 rounded-2xl bg-emerald-600 text-white font-bold text-sm shadow-[0_4px_0_#065F46]">
            Lihat Hasil Akhir
          </button>
        </div>
      </div>
    </section>

    <!-- =========================================================
         3. HALAMAN MATERI ANALISIS DATA & PELUANG (TEMA DAPUR)
         ========================================================= -->
    <section id="screen-materi" class="hidden space-y-6">
      <div class="bg-white rounded-3xl border-2 border-emerald-300 p-6 sm:p-8 shadow-sm space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <span class="inline-block bg-emerald-100 text-emerald-800 font-bold text-xs px-3 py-1 rounded-full mb-1">
              Buku Resep Matematika Dapur
            </span>
            <h2 class="font-display text-2xl sm:text-3xl font-bold text-gray-900">
              📖 Materi: Analisis Data &amp; Peluang di Restoran
            </h2>
          </div>
          <button onclick="navigateTo('pg')" class="btn-game px-4 py-2.5 rounded-2xl bg-orange-500 text-white font-bold text-sm shadow-[0_4px_0_#C2410C]">
            Lanjut Latihan Soal →
          </button>
        </div>
        <p class="text-sm sm:text-base text-gray-600 leading-relaxed">
          Di dapur restoran, matematika dipakai setiap hari: mendata pesanan sup hangat, membaca diagram batang penjualan roti, menghitung rata-rata porsi bahan, hingga memperkirakan peluang pelanggan memilih minuman segar!
        </p>
      </div>

      <!-- 1. Mengumpulkan & Menyajikan Data (Tabel + Diagram Batang Interaktif) -->
      <div class="bg-white rounded-3xl border-2 border-amber-200 p-6 sm:p-8 shadow-sm space-y-6">
        <div class="flex items-center gap-3">
          <span class="text-3xl">📊</span>
          <div>
            <h3 class="font-display text-xl sm:text-2xl font-bold text-gray-900">
              1 &amp; 2. Mengumpulkan serta Menyajikan Data dalam Tabel dan Diagram
            </h3>
            <p class="text-xs sm:text-sm text-gray-500">
              Contoh: Pencatatan porsi hidangan makan siang di Restoran "Koki Ceria" (total 40 porsi).
            </p>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <!-- Tabel Frekuensi -->
          <div class="lg:col-span-5 overflow-x-auto">
            <table class="w-full text-left border-collapse rounded-2xl overflow-hidden border border-amber-200 text-sm">
              <thead>
                <tr class="bg-amber-400 text-gray-900">
                  <th class="p-3 font-bold">Menu Hidangan</th>
                  <th class="p-3 font-bold text-center">Jumlah Porsi</th>
                  <th class="p-3 font-bold text-right">Persentase</th>
                </tr>
              </thead>
              <tbody id="materialTableBody" class="divide-y divide-amber-100"></tbody>
            </table>
          </div>

          <!-- Diagram Batang Interaktif -->
          <div class="lg:col-span-7 bg-amber-50/70 rounded-2xl p-4 sm:p-5 border border-amber-200">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
              <span class="font-bold text-sm text-gray-800">📈 Diagram Batang Interaktif Porsi Menu</span>
              <span class="text-xs text-amber-800 bg-amber-200/80 px-2.5 py-1 rounded-full font-semibold">
                Klik batang untuk sorotan data
              </span>
            </div>
            <div id="interactiveBarChart" class="grid grid-cols-5 gap-2 sm:gap-4 items-end h-48 pt-6 px-2 border-b-2 border-amber-300"></div>
            <div id="chartHighlightInfo" class="mt-3 text-xs sm:text-sm font-semibold text-orange-800 bg-white rounded-xl p-3 border border-amber-200">
              Arahkan atau klik salah satu menu pada diagram batang untuk melihat detail porsi dan kesimpulannya.
            </div>
          </div>
        </div>
      </div>

      <!-- 3 & 4. Menafsirkan Data, Kesimpulan, Mean, Median, Modus -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <div class="bg-white rounded-3xl border-2 border-sky-200 p-6 shadow-sm space-y-3">
          <div class="flex items-center gap-2.5">
            <span class="text-2xl">🔍</span>
            <h3 class="font-display text-xl font-bold text-gray-900">3. Menafsirkan Data &amp; Kesimpulan</h3>
          </div>
          <p class="text-sm text-gray-700 leading-relaxed">
            Menafsirkan data berarti membaca makna angka pada tabel atau diagram. Dari data 40 porsi restoran di atas:
          </p>
          <ul class="text-sm text-gray-700 space-y-2 list-disc pl-5">
            <li><strong>Menu terlaris:</strong> Nasi Goreng Seafood (12 porsi = 30%), sedangkan menu paling sedikit dipesan adalah Salad Sayur (4 porsi = 10%).</li>
            <li><strong>Kesimpulan dapur:</strong> Koki perlu menyiapkan stok bahan bumbu nasi goreng lebih banyak saat makan siang dibanding sayuran mentah.</li>
          </ul>
        </div>

        <div class="bg-white rounded-3xl border-2 border-orange-200 p-6 shadow-sm space-y-3">
          <div class="flex items-center gap-2.5">
            <span class="text-2xl">⚖️</span>
            <h3 class="font-display text-xl font-bold text-gray-900">4. Mean, Median, dan Modus</h3>
          </div>
          <p class="text-sm text-gray-700 leading-relaxed">
            Misalkan waktu memasak (dalam menit) untuk 5 pesanan omelet adalah: <strong>6, 8, 8, 10, 13</strong>.
          </p>
          <div class="bg-orange-50 rounded-2xl p-3.5 text-sm space-y-1.5 border border-orange-200">
            <p><strong>• Mean (Rata-rata):</strong> \(\frac{6 + 8 + 8 + 10 + 13}{5} = \frac{45}{5} = \mathbf{9\text{ menit}}\)</p>
            <p><strong>• Median (Nilai Tengah):</strong> Data terurut 6, 8, <strong>8</strong>, 10, 13 → nilai tengahnya <strong>8 menit</strong>.</p>
            <p><strong>• Modus (Paling Sering Muncul):</strong> Angka <strong>8</strong> muncul 2 kali → modus = <strong>8 menit</strong>.</p>
          </div>
        </div>
      </div>

      <!-- 5 & 6. Peluang & Penerapan Sehari-hari -->
      <div class="bg-white rounded-3xl border-2 border-purple-200 p-6 sm:p-8 shadow-sm space-y-4">
        <div class="flex items-center gap-3">
          <span class="text-3xl">🎲</span>
          <div>
            <h3 class="font-display text-xl sm:text-2xl font-bold text-gray-900">
              5 &amp; 6. Memahami Peluang &amp; Penerapan Kehidupan Sehari-hari
            </h3>
            <p class="text-xs sm:text-sm text-gray-500">
              Rumus Peluang Kejadian A: \(P(A) = \frac{n(A)}{n(S)}\), dengan \(0 \le P(A) \le 1\).
            </p>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-sm text-gray-700">
          <div class="bg-purple-50 rounded-2xl p-4 border border-purple-200 space-y-1.5">
            <h4 class="font-bold text-purple-900">Contoh Peluang di Keranjang Buah Dapur</h4>
            <p>Di dalam keranjang terdapat <strong>5 apel merah</strong>, <strong>3 mangga</strong>, dan <strong>2 jeruk</strong>. Total buah \(n(S) = 10\).</p>
            <p>Peluang terambil 1 buah mangga secara acak: \(P(\text{Mangga}) = \frac{3}{10} = 0,3\) (atau \(30\%\)).</p>
          </div>
          <div class="bg-rose-50 rounded-2xl p-4 border border-rose-200 space-y-1.5">
            <h4 class="font-bold text-rose-900">Penerapan Nyata di Restoran</h4>
            <p>Pemilik kafe mencatat data pelanggan sore hari dan peluang memesan es teh manis adalah \(\frac{7}{10}\).</p>
            <p>Jika diperkirakan ada 50 pelanggan, perkiraan pesanan es teh manis adalah \(\frac{7}{10} \times 50 = \mathbf{35\text{ gelas}}\).</p>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         4. LATIHAN 20 SOAL PILIHAN GANDA (SATU PER SATU)
         ========================================================= -->
    <section id="screen-pg" class="hidden space-y-5">
      <!-- Header & Indikator Progres PG -->
      <div class="bg-white rounded-3xl border-2 border-orange-300 p-5 sm:p-6 shadow-sm space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <span class="inline-block bg-orange-100 text-orange-800 font-bold text-xs px-3 py-1 rounded-full mb-1">
              Latihan Pilihan Ganda • 20 Soal × 2 Poin = Maks 40 Poin
            </span>
            <h2 class="font-display text-2xl sm:text-3xl font-bold text-gray-900">
              📝 Tantangan Pilihan Ganda Chef
            </h2>
          </div>
          <div class="flex items-center gap-3">
            <div class="bg-amber-50 border border-amber-300 rounded-2xl px-4 py-2 text-center">
              <div id="pgAnsweredCount" class="font-display font-bold text-base sm:text-lg text-amber-800">0 / 20</div>
              <div class="text-[11px] font-semibold text-gray-600">Terjawab</div>
            </div>
            <div class="bg-orange-50 border border-orange-300 rounded-2xl px-4 py-2 text-center">
              <div id="pgCurrentScore" class="font-display font-bold text-base sm:text-lg text-orange-600">0 / 40</div>
              <div class="text-[11px] font-semibold text-gray-600">Skor PG</div>
            </div>
          </div>
        </div>

        <!-- Progress Bar -->
        <div class="space-y-1.5">
          <div class="flex justify-between text-xs font-bold text-gray-600">
            <span id="pgQuestionNumberLabel">Soal Nomor 1 dari 20</span>
            <span id="pgProgressPercent">5%</span>
          </div>
          <div class="w-full h-3.5 bg-amber-100 rounded-full overflow-hidden border border-amber-200">
            <div id="pgProgressBar" class="h-full bg-gradient-to-r from-amber-400 to-orange-500 transition-all duration-300" style="width: 5%"></div>
          </div>
        </div>

        <!-- Navigasi Cepat Nomor Soal -->
        <div id="pgQuickNav" class="flex flex-wrap gap-1.5 pt-1"></div>
      </div>

      <!-- Kartu Soal PG Aktif -->
      <div id="pgQuestionCard" class="bg-white rounded-3xl border-4 border-amber-200 p-6 sm:p-8 shadow-md space-y-6">
        <div class="flex items-start justify-between gap-3">
          <div>
            <span id="pgTopicBadge" class="inline-block bg-emerald-100 text-emerald-800 text-xs font-bold px-3 py-1 rounded-full mb-2">
              Tujuan 1: Mengumpulkan Data
            </span>
            <h3 id="pgQuestionText" class="text-base sm:text-xl font-bold text-gray-900 leading-relaxed">
              Memuat soal...
            </h3>
          </div>
          <span class="text-3xl shrink-0">🍳</span>
        </div>

        <!-- Kontainer Data Tabel / Ilustrasi Tambahan Soal (jika ada) -->
        <div id="pgExtraDataBox" class="hidden bg-amber-50/80 border-2 border-amber-200 rounded-2xl p-4 overflow-x-auto"></div>

        <!-- 5 Pilihan Jawaban A - E -->
        <div id="pgOptionsContainer" class="space-y-3"></div>

        <!-- Pembahasan Singkat Otomatis Setelah Menjawab -->
        <div id="pgFeedbackBox" class="hidden rounded-2xl p-4 sm:p-5 border-2 transition-all"></div>

        <!-- Tombol Sebelumnya & Selanjutnya -->
        <div class="pt-4 border-t border-gray-100 flex flex-wrap items-center justify-between gap-3">
          <button
            id="pgPrevBtn"
            onclick="changePgQuestion(-1)"
            class="btn-game px-5 py-3 rounded-2xl bg-gray-100 hover:bg-gray-200 text-gray-800 font-bold text-sm sm:text-base border border-gray-300 disabled:opacity-40 cursor-pointer"
          >
            ← Sebelumnya
          </button>

          <button
            id="pgNextBtn"
            onclick="changePgQuestion(1)"
            class="btn-game px-6 py-3 rounded-2xl bg-gradient-to-b from-orange-400 to-orange-600 text-white font-bold text-sm sm:text-base shadow-[0_4px_0_#9A3412] cursor-pointer"
          >
            Selanjutnya →
          </button>
        </div>
      </div>
    </section>

    <!-- =========================================================
         5. LATIHAN 10 SOAL ESSAY + RUBRIK PENILAIAN (0-2 POIN × 3)
         ========================================================= -->
    <section id="screen-essay" class="hidden space-y-5">
      <!-- Header & Indikator Progres Essay -->
      <div class="bg-white rounded-3xl border-2 border-sky-300 p-5 sm:p-6 shadow-sm space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <span class="inline-block bg-sky-100 text-sky-800 font-bold text-xs px-3 py-1 rounded-full mb-1">
              Latihan Essay • 10 Soal × 6 Poin = Maks 60 Poin
            </span>
            <h2 class="font-display text-2xl sm:text-3xl font-bold text-gray-900">
              ✍️ Tantangan Uraian (Essay) &amp; Rubrik Penilaian
            </h2>
          </div>
          <div class="flex items-center gap-3">
            <div class="bg-sky-50 border border-sky-300 rounded-2xl px-4 py-2 text-center">
              <div id="essayAnsweredCount" class="font-display font-bold text-base sm:text-lg text-sky-700">0 / 10</div>
              <div class="text-[11px] font-semibold text-gray-600">Terjawab</div>
            </div>
            <div class="bg-emerald-50 border border-emerald-300 rounded-2xl px-4 py-2 text-center">
              <div id="essayCurrentScore" class="font-display font-bold text-base sm:text-lg text-emerald-600">0 / 60</div>
              <div class="text-[11px] font-semibold text-gray-600">Skor Essay</div>
            </div>
          </div>
        </div>

        <!-- Progress Bar Essay -->
        <div class="space-y-1.5">
          <div class="flex justify-between text-xs font-bold text-gray-600">
            <span id="essayQuestionNumberLabel">Soal Essay Nomor 1 dari 10</span>
            <span id="essayProgressPercent">10%</span>
          </div>
          <div class="w-full h-3.5 bg-sky-100 rounded-full overflow-hidden border border-sky-200">
            <div id="essayProgressBar" class="h-full bg-gradient-to-r from-sky-400 to-blue-600 transition-all duration-300" style="width: 10%"></div>
          </div>
        </div>

        <!-- Navigasi Cepat Nomor Essay -->
        <div id="essayQuickNav" class="flex flex-wrap gap-1.5 pt-1"></div>
      </div>

      <!-- Kartu Soal Essay Aktif -->
      <div class="bg-white rounded-3xl border-4 border-sky-200 p-6 sm:p-8 shadow-md space-y-6">
        <div class="flex items-start justify-between gap-3">
          <div>
            <span id="essayTopicBadge" class="inline-block bg-purple-100 text-purple-800 text-xs font-bold px-3 py-1 rounded-full mb-2">
              Tujuan 4: Mean, Median, Modus
            </span>
            <h3 id="essayQuestionText" class="text-base sm:text-xl font-bold text-gray-900 leading-relaxed">
              Memuat soal essay...
            </h3>
          </div>
          <span class="text-3xl shrink-0">🍽️</span>
        </div>

        <!-- Kolom Ketik Jawaban Peserta Didik -->
        <div class="space-y-2">
          <label for="essayAnswerInput" class="block text-sm font-bold text-gray-800">
            Jawaban Uraian Kamu (Tulis konsep/rumus, langkah pengerjaan, dan jawaban akhir):
          </label>
          <textarea
            id="essayAnswerInput"
            rows="5"
            oninput="saveEssayAnswerText()"
            placeholder="Ketik langkah penyelesaian dan jawabanmu di sini..."
            class="w-full p-4 rounded-2xl border-2 border-sky-200 focus:border-sky-500 focus:ring-4 focus:ring-sky-100 outline-none text-sm sm:text-base leading-relaxed transition"
          ></textarea>
          <div class="flex flex-wrap items-center justify-between gap-2 text-xs text-gray-500">
            <span id="essaySaveStatus">✅ Otomatis tersimpan saat diketik</span>
            <button
              type="button"
              onclick="toggleEssayGuide()"
              class="text-sky-700 font-bold hover:underline cursor-pointer"
            >
              🔍 Lihat Pedoman Jawaban &amp; Pembahasan
            </button>
          </div>
        </div>

        <!-- Pedoman Jawaban Essay (Bisa dibuka/tutup saat pemeriksaan) -->
        <div id="essayGuideBox" class="hidden bg-sky-50 border-2 border-sky-200 rounded-2xl p-4 space-y-2 text-sm text-gray-800">
          <div class="font-bold text-sky-900">📌 Pedoman Jawaban &amp; Kunci Penyelesaian:</div>
          <p id="essayGuideText" class="leading-relaxed"></p>
        </div>

        <!-- Rubrik Penilaian Essay (0-2 Konsep/Rumus, 0-2 Langkah Pengerjaan, 0-2 Jawaban Akhir) -->
        <div class="bg-amber-50/90 border-2 border-amber-300 rounded-2xl p-4 sm:p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h4 class="font-display text-base sm:text-lg font-bold text-gray-900">
                ⚖️ Rubrik Penilaian Essay (Guru / Penilaian Mandiri)
              </h4>
              <p class="text-xs text-gray-600">
                Setiap aspek bernilai <strong>0–2 poin</strong> (Total maksimal <strong>6 poin</strong> per soal).
              </p>
            </div>
            <span id="essayItemScoreBadge" class="bg-amber-400 text-gray-900 font-display font-bold text-sm px-3.5 py-1.5 rounded-xl">
              Nilai Soal Ini: 0 / 6
            </span>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
            <!-- Aspek 1: Konsep atau Rumus (0-2) -->
            <div class="bg-white rounded-xl p-3.5 border border-amber-200 space-y-2">
              <div class="text-xs font-bold text-gray-800">1. Konsep atau Rumus (0–2)</div>
              <p class="text-[11px] text-gray-500">0: Kosong/salah • 1: Kurang tepat • 2: Tepat</p>
              <div class="flex gap-1.5">
                <button type="button" onclick="setRubricScore('concept', 0)" data-rubric="concept-0" class="rubric-btn flex-1 py-2 rounded-lg font-bold text-xs border">0</button>
                <button type="button" onclick="setRubricScore('concept', 1)" data-rubric="concept-1" class="rubric-btn flex-1 py-2 rounded-lg font-bold text-xs border">1</button>
                <button type="button" onclick="setRubricScore('concept', 2)" data-rubric="concept-2" class="rubric-btn flex-1 py-2 rounded-lg font-bold text-xs border">2</button>
              </div>
            </div>

            <!-- Aspek 2: Langkah Pengerjaan (0-2) -->
            <div class="bg-white rounded-xl p-3.5 border border-amber-200 space-y-2">
              <div class="text-xs font-bold text-gray-800">2. Langkah Pengerjaan (0–2)</div>
              <p class="text-[11px] text-gray-500">0: Tidak ada • 1: Sebagian benar • 2: Runtut &amp; benar</p>
              <div class="flex gap-1.5">
                <button type="button" onclick="setRubricScore('steps', 0)" data-rubric="steps-0" class="rubric-btn flex-1 py-2 rounded-lg font-bold text-xs border">0</button>
                <button type="button" onclick="setRubricScore('steps', 1)" data-rubric="steps-1" class="rubric-btn flex-1 py-2 rounded-lg font-bold text-xs border">1</button>
                <button type="button" onclick="setRubricScore('steps', 2)" data-rubric="steps-2" class="rubric-btn flex-1 py-2 rounded-lg font-bold text-xs border">2</button>
              </div>
            </div>

            <!-- Aspek 3: Jawaban Akhir (0-2) -->
            <div class="bg-white rounded-xl p-3.5 border border-amber-200 space-y-2">
              <div class="text-xs font-bold text-gray-800">3. Jawaban Akhir (0–2)</div>
              <p class="text-[11px] text-gray-500">0: Salah/kosong • 1: Angka/satuan kurang • 2: Tepat</p>
              <div class="flex gap-1.5">
                <button type="button" onclick="setRubricScore('final', 0)" data-rubric="final-0" class="rubric-btn flex-1 py-2 rounded-lg font-bold text-xs border">0</button>
                <button type="button" onclick="setRubricScore('final', 1)" data-rubric="final-1" class="rubric-btn flex-1 py-2 rounded-lg font-bold text-xs border">1</button>
                <button type="button" onclick="setRubricScore('final', 2)" data-rubric="final-2" class="rubric-btn flex-1 py-2 rounded-lg font-bold text-xs border">2</button>
              </div>
            </div>
          </div>
        </div>

        <!-- Tombol Sebelumnya & Selanjutnya Essay -->
        <div class="pt-4 border-t border-gray-100 flex flex-wrap items-center justify-between gap-3">
          <button
            id="essayPrevBtn"
            onclick="changeEssayQuestion(-1)"
            class="btn-game px-5 py-3 rounded-2xl bg-gray-100 hover:bg-gray-200 text-gray-800 font-bold text-sm sm:text-base border border-gray-300 disabled:opacity-40 cursor-pointer"
          >
            ← Sebelumnya
          </button>

          <button
            id="essayNextBtn"
            onclick="changeEssayQuestion(1)"
            class="btn-game px-6 py-3 rounded-2xl bg-gradient-to-b from-sky-500 to-blue-600 text-white font-bold text-sm sm:text-base shadow-[0_4px_0_#1E40AF] cursor-pointer"
          >
            Selanjutnya →
          </button>
        </div>
      </div>
    </section>

    <!-- =========================================================
         6. HALAMAN REFLEKSI (12 PERTANYAAN REFLEKSI)
         ========================================================= -->
    <section id="screen-refleksi" class="hidden space-y-6">
      <div class="bg-white rounded-3xl border-2 border-purple-300 p-6 sm:p-8 shadow-sm space-y-2">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <span class="inline-block bg-purple-100 text-purple-800 font-bold text-xs px-3 py-1 rounded-full mb-1">
              Jurnal Refleksi Chef
            </span>
            <h2 class="font-display text-2xl sm:text-3xl font-bold text-gray-900">
              💭 12 Pertanyaan Refleksi Pembelajaran
            </h2>
          </div>
          <span id="reflectionAnsweredBadge" class="bg-purple-50 border border-purple-200 text-purple-900 font-bold text-xs sm:text-sm px-4 py-2 rounded-2xl">
            Terisi: 0 / 12
          </span>
        </div>
        <p class="text-sm text-gray-600">
          Renungkan pengalaman belajarmu selama bermain Cooking Math Adventure. Semua jawaban otomatis tersimpan!
        </p>
      </div>

      <div id="reflectionList" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>

      <div class="flex justify-end">
        <button onclick="navigateTo('hasil')" class="btn-game px-6 py-3.5 rounded-2xl bg-gradient-to-b from-purple-500 to-indigo-600 text-white font-bold text-base shadow-[0_5px_0_#3730A3] cursor-pointer">
          Lihat Halaman Hasil Akhir 🏆
        </button>
      </div>
    </section>

    <!-- =========================================================
         7. HALAMAN HASIL AKHIR & PREDIKAT CHEF
         ========================================================= -->
    <section id="screen-hasil" class="hidden space-y-6">
      <div class="print-card bg-white rounded-3xl border-4 border-amber-400 p-6 sm:p-10 shadow-xl space-y-6">
        <!-- Kop Hasil -->
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 border-b-2 border-amber-100 pb-5">
          <div>
            <span class="inline-block bg-amber-100 text-amber-900 font-bold text-xs px-3 py-1 rounded-full mb-1">
              Rapor &amp; Sertifikat Pencapaian Dapur
            </span>
            <h2 class="font-display text-2xl sm:text-4xl font-bold text-gray-900">
              🏆 Hasil Akhir Petualangan Memasak
            </h2>
            <p class="text-xs sm:text-sm text-gray-500 mt-1">
              COOKING MATH ADVENTURE • Materi Analisis Data &amp; Peluang
            </p>
          </div>
          <div id="resultBadgeEmoji" class="text-5xl sm:text-6xl self-start sm:self-center">👨‍🍳</div>
        </div>

        <!-- Identitas Peserta Didik -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 bg-amber-50/80 rounded-2xl p-4 sm:p-5 border border-amber-200">
          <div>
            <div class="text-xs font-semibold text-gray-500 uppercase">Nama Peserta Didik</div>
            <div id="resStudentName" class="font-display text-lg sm:text-xl font-bold text-gray-900">-</div>
          </div>
          <div>
            <div class="text-xs font-semibold text-gray-500 uppercase">Kelas</div>
            <div id="resStudentClass" class="font-display text-lg sm:text-xl font-bold text-gray-900">-</div>
          </div>
        </div>

        <!-- Rincian Nilai -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div class="bg-orange-50 border-2 border-orange-200 rounded-2xl p-4 text-center">
            <div class="text-xs font-bold text-orange-800 uppercase">Nilai Pilihan Ganda</div>
            <div id="resPgScore" class="font-display text-3xl sm:text-4xl font-bold text-orange-600 my-1">0</div>
            <div class="text-xs text-gray-600">Maksimal 40 Poin (20 × 2)</div>
          </div>

          <div class="bg-sky-50 border-2 border-sky-200 rounded-2xl p-4 text-center">
            <div class="text-xs font-bold text-sky-800 uppercase">Nilai Essay</div>
            <div id="resEssayScore" class="font-display text-3xl sm:text-4xl font-bold text-sky-600 my-1">0</div>
            <div class="text-xs text-gray-600">Maksimal 60 Poin (10 × 6)</div>
          </div>

          <div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-4 text-center">
            <div class="text-xs font-bold text-emerald-800 uppercase">Nilai Total</div>
            <div id="resTotalScore" class="font-display text-3xl sm:text-4xl font-bold text-emerald-600 my-1">0</div>
            <div class="text-xs text-gray-600">Skala 0 – 100</div>
          </div>
        </div>

        <!-- Predikat & Pesan Apresiasi -->
        <div class="bg-gradient-to-r from-amber-100 via-yellow-50 to-orange-100 border-2 border-amber-300 rounded-2xl p-5 text-center space-y-2">
          <div class="text-xs font-bold uppercase tracking-wider text-amber-800">Predikat Pencapaian</div>
          <div id="resPredicate" class="font-display text-2xl sm:text-3xl font-bold text-gray-900">
            Perlu Berlatih Lagi
          </div>
          <p id="resPredicateDesc" class="text-sm text-gray-700 max-w-2xl mx-auto">
            Terus asah kemampuan analisis data dan peluangmu di dapur restoran!
          </p>
        </div>

        <!-- Tabel Acuan Predikat -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-center text-xs">
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-2.5">
            <div class="font-bold text-emerald-800">90 – 100</div>
            <div class="text-gray-700">Master Chef Matematika</div>
          </div>
          <div class="bg-sky-50 border border-sky-200 rounded-xl p-2.5">
            <div class="font-bold text-sky-800">80 – 89</div>
            <div class="text-gray-700">Chef Hebat</div>
          </div>
          <div class="bg-amber-50 border border-amber-200 rounded-xl p-2.5">
            <div class="font-bold text-amber-800">70 – 79</div>
            <div class="text-gray-700">Chef Berkembang</div>
          </div>
          <div class="bg-rose-50 border border-rose-200 rounded-xl p-2.5">
            <div class="font-bold text-rose-800">Di bawah 70</div>
            <div class="text-gray-700">Perlu Berlatih Lagi</div>
          </div>
        </div>

        <!-- Ringkasan Jawaban Refleksi saat Dicetak -->
        <div id="printReflectionSummary" class="hidden print:block space-y-2 pt-4 border-t border-gray-300">
          <h3 class="font-bold text-base">Ringkasan Refleksi Peserta Didik</h3>
          <div id="printReflectionContent" class="text-xs space-y-1.5"></div>
        </div>

        <!-- Tombol Cetak Hasil & Ulangi Permainan -->
        <div class="no-print pt-4 border-t border-gray-100 flex flex-wrap items-center justify-center sm:justify-between gap-3">
          <button
            onclick="printResultPage()"
            class="btn-game px-6 py-3.5 rounded-2xl bg-gradient-to-b from-sky-500 to-blue-600 text-white font-bold text-sm sm:text-base shadow-[0_5px_0_#1E40AF] flex items-center gap-2 cursor-pointer"
          >
            <span>🖨️ Cetak Hasil</span>
          </button>

          <button
            onclick="repeatGameConfirm()"
            class="btn-game px-6 py-3.5 rounded-2xl bg-gradient-to-b from-amber-400 to-orange-500 text-white font-bold text-sm sm:text-base shadow-[0_5px_0_#C2410C] flex items-center gap-2 cursor-pointer"
          >
            <span>🔄 Ulangi Permainan</span>
          </button>
        </div>
      </div>
    </section>

  </main>

  <!-- Footer Ringkas -->
  <footer class="no-print bg-white/80 border-t border-amber-200 py-4 px-4 text-center text-xs text-gray-500">
    COOKING MATH ADVENTURE: PETUALANGAN MEMASAK • Analisis Data &amp; Peluang • Progres Tersimpan Otomatis
  </footer>

  <script>
    /* =====================================================================
       KUNCI PENYIMPANAN LOCALSTORAGE & KONFIGURASI GAME
       ===================================================================== */
    const STORAGE_KEY = 'cooking_math_adventure_state_v1';

    // Data contoh materi tabel & diagram batang dapur
    const KITCHEN_MENU_DATA = [
      { name: 'Nasi Goreng', emoji: '🍳', count: 12, color: 'bg-orange-500' },
      { name: 'Sup Ayam', emoji: '🍲', count: 9, color: 'bg-amber-400' },
      { name: 'Pizza Mini', emoji: '🍕', count: 8, color: 'bg-red-500' },
      { name: 'Jus Buah', emoji: '🥤', count: 7, color: 'bg-emerald-500' },
      { name: 'Salad Segar', emoji: '🥗', count: 4, color: 'bg-lime-500' }
    ];

    // 5 Level Permainan Misi Memasak
    const LEVELS_DATA = [
      {
        level: 1,
        title: 'Warung Sarapan: Kumpul & Baca Data',
        emoji: '🥞',
        objective: 'Mengumpulkan data & membaca tabel/diagram pesanan pagi.',
        pgIndices: [0, 1, 2, 3],
        essayIndices: [0],
        badgeBg: 'from-amber-400 to-orange-500'
      },
      {
        level: 2,
        title: 'Kedai Jus & Roti: Tafsir & Kesimpulan',
        emoji: '🥐',
        objective: 'Menafsirkan informasi diagram & menarik kesimpulan tepat.',
        pgIndices: [4, 5, 6, 7],
        essayIndices: [1, 2],
        badgeBg: 'from-emerald-400 to-teal-600'
      },
      {
        level: 3,
        title: 'Dapur Utama: Mean, Median & Modus',
        emoji: '🍝',
        objective: 'Menghitung rata-rata, nilai tengah, dan modus waktu & porsi.',
        pgIndices: [8, 9, 10, 11],
        essayIndices: [3, 4, 5],
        badgeBg: 'from-sky-400 to-blue-600'
      },
      {
        level: 4,
        title: 'Pantry & Buah Segar: Peluang Kejadian',
        emoji: '🍉',
        objective: 'Menentukan ruang sampel dan menghitung peluang bahan/menu.',
        pgIndices: [12, 13, 14, 15],
        essayIndices: [6, 7],
        badgeBg: 'from-purple-400 to-indigo-600'
      },
      {
        level: 5,
        title: 'Restoran Bintang Lima: Aplikasi Nyata',
        emoji: '👨‍🍳',
        objective: 'Menerapkan analisis data & peluang untuk keputusan restoran.',
        pgIndices: [16, 17, 18, 19],
        essayIndices: [8, 9],
        badgeBg: 'from-rose-500 to-red-600'
      }
    ];

    /* =====================================================================
       BANK 20 SOAL PILIHAN GANDA (A-E) + KUNCI & PEMBAHASAN AKURAT
       Masing-masing soal bernilai 2 poin (Total 40 poin)
       ===================================================================== */
    const PG_QUESTIONS = [
      {
        id: 1,
        topic: 'Tujuan 1: Mengumpulkan Data',
        question: 'Chef Raka ingin mengetahui topping pizza favorit siswa di kantin sekolah. Cara paling tepat untuk mengumpulkan data tersebut secara langsung adalah...',
        tableHtml: null,
        options: [
          'Mengira-ngira sendiri tanpa bertanya kepada siapa pun',
          'Membagikan angket atau bertanya langsung kepada siswa yang membeli pizza',
          'Melihat harga keju mozzarella di supermarket',
          'Menghitung jumlah loyang di rak dapur',
          'Menebak dari warna kotak pizza'
        ],
        answer: 'B',
        explanation: 'Mengumpulkan data primer dilakukan dengan bertanya langsung atau angket kepada responden yang menjadi sumber data (siswa pembeli pizza).'
      },
      {
        id: 2,
        topic: 'Tujuan 1: Mengumpulkan Data',
        question: 'Saat mencatat banyak telur ayam di 6 keranjang dapur, diperoleh data: 12, 15, 10, 14, 15, dan 12 butir. Banyak data (n) yang dikumpulkan Chef Tika adalah...',
        tableHtml: null,
        options: [
          '5 data',
          '6 data',
          '12 data',
          '15 data',
          '78 data'
        ],
        answer: 'B',
        explanation: 'Terdapat 6 keranjang sehingga banyak datum (n) = 6. (Jumlah seluruh telur adalah 78 butir, bukan banyak data).'
      },
      {
        id: 3,
        topic: 'Tujuan 2: Menyajikan Data dalam Tabel',
        question: 'Perhatikan tabel penjualan minuman dingin di kafe selama 1 jam berikut. Berapa total seluruh gelas minuman yang terjual?',
        tableHtml: `<table class="w-full text-sm border-collapse bg-white rounded-xl overflow-hidden">
          <tr class="bg-amber-300 font-bold">
            <td class="p-2 border border-amber-200">Minuman</td>
            <td class="p-2 border border-amber-200 text-center">Es Teh</td>
            <td class="p-2 border border-amber-200 text-center">Es Jeruk</td>
            <td class="p-2 border border-amber-200 text-center">Es Kopi</td>
            <td class="p-2 border border-amber-200 text-center">Jus Mangga</td>
          </tr>
          <tr>
            <td class="p-2 border border-amber-200 font-semibold">Terjual (gelas)</td>
            <td class="p-2 border border-amber-200 text-center">14</td>
            <td class="p-2 border border-amber-200 text-center">11</td>
            <td class="p-2 border border-amber-200 text-center">9</td>
            <td class="p-2 border border-amber-200 text-center">6</td>
          </tr>
        </table>`,
        options: [
          '30 gelas',
          '36 gelas',
          '40 gelas',
          '44 gelas',
          '45 gelas'
        ],
        answer: 'C',
        explanation: 'Total minuman terjual = 14 + 11 + 9 + 6 = 40 gelas.'
      },
      {
        id: 4,
        topic: 'Tujuan 2: Menyajikan Data dalam Diagram',
        question: 'Pada diagram batang porsi bakso harian, tinggi batang hari Senin menunjukkan 25 mangkuk dan hari Selasa menunjukkan 35 mangkuk. Selisih porsi kedua hari tersebut adalah...',
        tableHtml: null,
        options: [
          '5 mangkuk',
          '10 mangkuk',
          '15 mangkuk',
          '20 mangkuk',
          '60 mangkuk'
        ],
        answer: 'B',
        explanation: 'Selisih porsi = 35 − 25 = 10 mangkuk.'
      },
      {
        id: 5,
        topic: 'Tujuan 3: Menafsirkan Data',
        question: 'Dari tabel penjualan minuman pada soal nomor 3 (Es Teh 14, Es Jeruk 11, Es Kopi 9, Jus Mangga 6), persentase penjualan Es Jeruk dari total 40 gelas adalah...',
        tableHtml: null,
        options: [
          '11%',
          '22,5%',
          '27,5%',
          '35%',
          '40%'
        ],
        answer: 'C',
        explanation: 'Persentase Es Jeruk = (11 / 40) × 100% = 0,275 × 100% = 27,5%.'
      },
      {
        id: 6,
        topic: 'Tujuan 3: Menarik Kesimpulan',
        question: 'Selama seminggu, pesanan sup hangat di restoran selalu di atas 30 porsi saat hujan, sedangkan saat cerah rata-rata hanya 12 porsi. Kesimpulan yang paling tepat adalah...',
        tableHtml: null,
        options: [
          'Sup hangat tidak pernah laku di restoran',
          'Cuaca hujan cenderung meningkatkan permintaan sup hangat',
          'Pelanggan tidak menyukai makanan berkuah',
          'Restoran harus menutup penjualan saat cuaca cerah',
          'Jumlah porsi sup selalu tetap setiap hari'
        ],
        answer: 'B',
        explanation: 'Data menunjukkan peningkatan pesanan signifikan saat hujan (30+ porsi) dibanding cuaca cerah (12 porsi), sehingga cuaca hujan berkaitan dengan naiknya permintaan sup hangat.'
      },
      {
        id: 7,
        topic: 'Tujuan 3: Menafsirkan Data',
        question: 'Sebuah toko kue mencatat jumlah kue tart terjual: Senin = 8, Selasa = 10, Rabu = 10, Kamis = 12, Jumat = 15. Pernyataan yang benar berdasarkan data tersebut adalah...',
        tableHtml: null,
        options: [
          'Penjualan tertinggi terjadi pada hari Senin',
          'Penjualan terendah terjadi pada hari Jumat',
          'Penjualan pada hari Selasa sama dengan hari Rabu',
          'Total kue terjual selama 5 hari adalah 50 buah',
          'Setiap hari penjualan selalu naik'
        ],
        answer: 'C',
        explanation: 'Baik Selasa maupun Rabu sama-sama terjual 10 kue tart. (Total seluruhnya = 8 + 10 + 10 + 12 + 15 = 55 buah).'
      },
      {
        id: 8,
        topic: 'Tujuan 3: Menarik Kesimpulan',
        question: 'Jika rata-rata kepuasan pelanggan terhadap menu ramen adalah 4,8 dari skala 5, kesimpulan yang paling sesuai bagi manajer restoran adalah...',
        tableHtml: null,
        options: [
          'Menu ramen perlu segera dihapus dari daftar menu',
          'Sebagian besar pelanggan sangat puas dengan menu ramen',
          'Tidak ada pelanggan yang mencoba menu ramen',
          'Harga ramen harus diturunkan hingga di bawah modal',
          'Rasa ramen selalu asin bagi semua pelanggan'
        ],
        answer: 'B',
        explanation: 'Skor rata-rata 4,8 mendekati nilai maksimum 5, menandakan tingkat kepuasan pelanggan sangat tinggi.'
      },
      {
        id: 9,
        topic: 'Tujuan 4: Menghitung Mean',
        question: 'Waktu mengukus dimsum (dalam menit) untuk 5 porsi adalah 8, 10, 12, 9, dan 11 menit. Mean (rata-rata) waktu mengukus adalah...',
        tableHtml: null,
        options: [
          '8 menit',
          '9 menit',
          '10 menit',
          '11 menit',
          '12 menit'
        ],
        answer: 'C',
        explanation: 'Mean = (8 + 10 + 12 + 9 + 11) / 5 = 50 / 5 = 10 menit.'
      },
      {
        id: 10,
        topic: 'Tujuan 4: Menghitung Median',
        question: 'Berat (dalam gram) 7 potong roti gandum adalah: 120, 95, 110, 135, 105, 115, 125. Median dari data tersebut adalah...',
        tableHtml: null,
        options: [
          '105 gram',
          '110 gram',
          '115 gram',
          '120 gram',
          '125 gram'
        ],
        answer: 'C',
        explanation: 'Urutkan data dari terkecil: 95, 105, 110, 115, 120, 125, 135. Data ke-4 (tengah dari 7 data) adalah 115 gram.'
      },
      {
        id: 11,
        topic: 'Tujuan 4: Menghitung Modus',
        question: 'Jumlah porsi nasi uduk yang terjual selama 8 hari berturut-turut adalah: 20, 25, 22, 25, 30, 25, 22, 28. Modus dari data tersebut adalah...',
        tableHtml: null,
        options: [
          '20',
          '22',
          '25',
          '28',
          '30'
        ],
        answer: 'C',
        explanation: 'Angka 25 muncul paling banyak (3 kali), sedangkan 22 muncul 2 kali dan lainnya 1 kali. Jadi modusnya adalah 25.'
      },
      {
        id: 12,
        topic: 'Tujuan 4: Mean & Median',
        question: 'Harga 6 potong kue donat (dalam ribuan rupiah) adalah: 6, 8, 10, 10, 12, 14. Nilai median dari harga donat tersebut adalah...',
        tableHtml: null,
        options: [
          '8 ribu',
          '9 ribu',
          '10 ribu',
          '11 ribu',
          '12 ribu'
        ],
        answer: 'C',
        explanation: 'Data sudah terurut (6 data). Nilai tengah berada di antara data ke-3 (10) dan ke-4 (10), sehingga median = (10 + 10) / 2 = 10 ribu rupiah.'
      },
      {
        id: 13,
        topic: 'Tujuan 5: Memahami Peluang',
        question: 'Di dalam stoples terdapat 4 kue cokelat, 3 kue keju, dan 3 kue stroberi. Jika Chef mengambil 1 kue secara acak tanpa melihat, peluang terambil kue keju adalah...',
        tableHtml: null,
        options: [
          '1/10',
          '3/10',
          '4/10',
          '7/10',
          '3/7'
        ],
        answer: 'B',
        explanation: 'Total kue n(S) = 4 + 3 + 3 = 10. Banyak kue keju n(K) = 3. Maka P(K) = 3/10.'
      },
      {
        id: 14,
        topic: 'Tujuan 5: Menghitung Peluang',
        question: 'Sebuah dadu khusus permainan restoran bersisi 6 diberi nomor menu 1 sampai 6. Peluang muncul nomor menu bilangan prima saat dadu dilempar sekali adalah...',
        tableHtml: null,
        options: [
          '1/6',
          '2/6',
          '3/6',
          '4/6',
          '5/6'
        ],
        answer: 'C',
        explanation: 'Bilangan prima pada dadu 1–6 adalah 2, 3, dan 5 (ada 3 angka). Maka peluangnya = 3/6 (atau 1/2).'
      },
      {
        id: 15,
        topic: 'Tujuan 5: Sifat Nilai Peluang',
        question: 'Pernyataan mengenai nilai peluang suatu kejadian di dapur berikut yang benar adalah...',
        tableHtml: null,
        options: [
          'Peluang dapat bernilai negatif seperti −0,2',
          'Peluang suatu kejadian selalu lebih besar dari 1',
          'Peluang kejadian yang pasti terjadi bernilai 1',
          'Peluang kejadian mustahil bernilai 100',
          'Peluang selalu dinyatakan dalam persen di atas 100%'
        ],
        answer: 'C',
        explanation: 'Nilai peluang selalu terletak pada rentang 0 sampai 1 (0 ≤ P ≤ 1). Kejadian pasti bernilai 1 dan kejadian mustahil bernilai 0.'
      },
      {
        id: 16,
        topic: 'Tujuan 5: Menghitung Peluang',
        question: 'Sebuah kantong berisi 6 tomat merah dan 6 tomat hijau. Peluang terambil 1 tomat merah secara acak dalam bentuk desimal adalah...',
        tableHtml: null,
        options: [
          '0,25',
          '0,4',
          '0,5',
          '0,6',
          '0,75'
        ],
        answer: 'C',
        explanation: 'Total tomat = 12, tomat merah = 6. Peluang = 6/12 = 1/2 = 0,5.'
      },
      {
        id: 17,
        topic: 'Tujuan 6: Penerapan Kehidupan Sehari-hari',
        question: 'Berdasarkan catatan pekan lalu, peluang pelanggan memesan es campur di kedai adalah 2/5. Jika hari ini diperkirakan datang 60 pelanggan, perkiraan banyak pesanan es campur adalah...',
        tableHtml: null,
        options: [
          '12 porsi',
          '18 porsi',
          '24 porsi',
          '30 porsi',
          '36 porsi'
        ],
        answer: 'C',
        explanation: 'Frekuensi harapan = peluang × banyak percobaan = (2/5) × 60 = 2 × 12 = 24 porsi.'
      },
      {
        id: 18,
        topic: 'Tujuan 6: Penerapan Kehidupan Sehari-hari',
        question: 'Sebuah adonan kue membutuhkan tepung terigu sebanyak 250 gram per loyang. Data 5 loyang pertama memakai tepung: 250, 245, 255, 250, 250 gram. Rata-rata pemakaian tepung per loyang adalah...',
        tableHtml: null,
        options: [
          '245 gram',
          '248 gram',
          '250 gram',
          '252 gram',
          '255 gram'
        ],
        answer: 'C',
        explanation: 'Jumlah tepung = 250 + 245 + 255 + 250 + 250 = 1.250 gram. Rata-rata = 1.250 / 5 = 250 gram.'
      },
      {
        id: 19,
        topic: 'Tujuan 6: Penerapan Kehidupan Sehari-hari',
        question: 'Dari 25 paket nasi kotak yang disiapkan untuk acara, 15 paket berisi ayam bakar dan 10 paket berisi ikan goreng. Jika diambil 1 kotak secara acak, peluang terambil paket ikan goreng adalah...',
        tableHtml: null,
        options: [
          '2/5',
          '3/5',
          '1/2',
          '10/15',
          '15/25'
        ],
        answer: 'A',
        explanation: 'Peluang paket ikan goreng = 10/25 = 2/5.'
      },
      {
        id: 20,
        topic: 'Tujuan 6: Penerapan Kehidupan Sehari-hari',
        question: 'Chef ingin menentukan ukuran porsi pasta yang paling umum dipesan pelanggan agar stok mangkuk sesuai. Ukuran statistika paling tepat untuk menentukan kategori paling sering muncul adalah...',
        tableHtml: null,
        options: [
          'Modus',
          'Selisih maksimum',
          'Jangkauan terendah',
          'Jumlah seluruh data',
          'Pembagian dua'
        ],
        answer: 'A',
        explanation: 'Modus adalah ukuran pemusatan data untuk mengetahui kategori atau nilai yang paling sering muncul.'
      }
    ];

    /* =====================================================================
       BANK 10 SOAL ESSAY + PEDOMAN JAWABAN & KUNCI PERHITUNGAN
       Masing-masing soal bernilai 6 poin (Konsep 0-2, Langkah 0-2, Akhir 0-2)
       ===================================================================== */
    const ESSAY_QUESTIONS = [
      {
        id: 1,
        topic: 'Tujuan 1 & 2: Mengumpulkan & Menyajikan Data',
        question: 'Seorang koki mencatat buah potong yang disiapkan untuk sarapan: Apel (8), Pisang (12), Semangka (10), Melon (6). Buatlah tabel distribusi frekuensi sederhana beserta kolom persentasenya, lalu tentukan jumlah seluruh buah!',
        guide: 'Total buah = 8 + 12 + 10 + 6 = 36 buah. Persentase masing-masing: Apel = 8/36 = 22,22%, Pisang = 12/36 = 33,33%, Semangka = 10/36 = 27,78%, Melon = 6/36 = 16,67% (total ≈ 100%).'
      },
      {
        id: 2,
        topic: 'Tujuan 2 & 3: Menyajikan & Menafsirkan Data',
        question: 'Dalam 5 hari, jumlah porsi soto ayam terjual berturut-turut: Senin 18, Selasa 22, Rabu 15, Kamis 25, Jumat 30. Jelaskan perbandingan penjualan hari terendah dan tertinggi, serta kesimpulan yang dapat diambil untuk persiapan bahan!',
        guide: 'Terendah pada hari Rabu (15 porsi) dan tertinggi pada hari Jumat (30 porsi), selisih 15 porsi (atau dua kali lipat). Kesimpulan: menjelang akhir pekan (Kamis–Jumat) stok bahan soto perlu ditambah dibanding pertengahan minggu.'
      },
      {
        id: 3,
        topic: 'Tujuan 3: Menafsirkan Data & Menarik Kesimpulan',
        question: 'Diagram penjualan es krim menunjukkan bahwa rasa Cokelat terjual 24 cup, Stroberi 16 cup, dan Vanila 10 cup. Jika kamu menjadi pengelola kedai, keputusan apa yang kamu ambil berdasarkan penafsiran data tersebut?',
        guide: 'Total penjualan = 50 cup (Cokelat 48%, Stroberi 32%, Vanila 20%). Keputusan: prioritaskan stok rasa Cokelat sebagai best seller, sediakan stok cukup untuk Stroberi, dan buat paket promo/kombinasi agar Vanila ikut meningkat.'
      },
      {
        id: 4,
        topic: 'Tujuan 4: Menghitung Mean',
        question: 'Waktu (dalam menit) yang dibutuhkan 6 juru masak untuk menyiapkan satu loyang kue brownies adalah: 14, 16, 12, 18, 15, dan 15 menit. Hitunglah nilai mean (rata-rata) waktu tersebut!',
        guide: 'Mean = (14 + 16 + 12 + 18 + 15 + 15) / 6 = 90 / 6 = 15 menit.'
      },
      {
        id: 5,
        topic: 'Tujuan 4: Menghitung Median',
        question: 'Tentukan median dari data harga (dalam ribu rupiah) 7 menu minuman di kafe berikut setelah diurutkan: 18, 12, 25, 15, 20, 14, 22.',
        guide: 'Urutan data dari terkecil: 12, 14, 15, 18, 20, 22, 25. Karena ada 7 data (ganjil), median berada di posisi ke-(7+1)/2 = ke-4, yaitu 18 (Rp18.000).'
      },
      {
        id: 6,
        topic: 'Tujuan 4: Menghitung Modus',
        question: 'Catatan jumlah gelas kopi susu yang laku selama 9 hari adalah: 30, 35, 30, 40, 32, 30, 35, 28, 35. Tentukan modus dari data tersebut dan jelaskan alasannya!',
        guide: 'Frekuensi kemunculan: 30 muncul 3 kali, 35 muncul 3 kali, 40 muncul 1 kali, 32 muncul 1 kali, 28 muncul 1 kali. Data ini bimodal dengan modus 30 dan 35 karena keduanya paling sering muncul (3 kali).'
      },
      {
        id: 7,
        topic: 'Tujuan 5: Memahami & Menghitung Peluang',
        question: 'Di atas meja saji terdapat 9 mangkuk sup: 4 sup jamur, 3 sup jagung, dan 2 sup kacang merah. Jika seseorang mengambil 1 mangkuk secara acak, hitunglah peluang terambil sup jagung dan peluang bukan sup jamur!',
        guide: 'Total mangkuk n(S) = 9. P(Sup Jagung) = 3/9 = 1/3. Bukan sup jamur = sup jagung + sup kacang merah = 3 + 2 = 5 mangkuk, sehingga P(bukan sup jamur) = 5/9.'
      },
      {
        id: 8,
        topic: 'Tujuan 5: Menghitung Peluang',
        question: 'Sebuah roda putar undian diskon restoran dibagi menjadi 8 juring sama besar: 4 juring diskon 10%, 2 juring diskon 20%, 1 juring gratis minuman, dan 1 juring coba lagi. Berapa peluang mendapatkan diskon 20% atau gratis minuman?',
        guide: 'Total juring n(S) = 8. Kejadian (diskon 20% atau gratis minuman) = 2 + 1 = 3 juring. Peluang = 3/8.'
      },
      {
        id: 9,
        topic: 'Tujuan 6: Penerapan Analisis Data di Dapur',
        question: 'Sebuah restoran mencatat jumlah porsi nasi goreng selama 4 hari: 40, 45, 50, dan 45 porsi. Hitunglah rata-rata porsi per hari dan jelaskan manfaatnya bagi perencanaan belanja bahan pokok!',
        guide: 'Rata-rata = (40 + 45 + 50 + 45) / 4 = 180 / 4 = 45 porsi/hari. Manfaatnya: membantu koki memperkirakan kebutuhan beras, telur, dan bumbu agar tidak kekurangan atau terlalu banyak sisa bahan.'
      },
      {
        id: 10,
        topic: 'Tujuan 6: Penerapan Peluang di Restoran',
        question: 'Dari 80 pelanggan yang datang ke restoran pada hari Minggu, 20 pelanggan memesan menu pedas level 5. Tentukan peluang empirik pelanggan memesan level 5, lalu perkirakan jumlah pemesan level 5 jika besok datang 120 pelanggan!',
        guide: 'Peluang empirik = 20/80 = 1/4 (atau 0,25 / 25%). Perkiraan untuk 120 pelanggan = (1/4) × 120 = 30 pelanggan.'
      }
    ];

    /* =====================================================================
       12 PERTANYAAN REFLEKSI PEMBELAJARAN
       ===================================================================== */
    const REFLECTION_QUESTIONS = [
      'Bagian mana dari materi Analisis Data dan Peluang yang paling mudah kamu pahami saat bermain game memasak ini?',
      'Bagian mana (mengumpulkan data, tabel/diagram, menafsirkan data, mean/median/modus, atau peluang) yang masih menantang bagimu?',
      'Bagaimana cara membedakan mean, median, dan modus berdasarkan contoh kejadian di dapur atau restoran?',
      'Mengapa menyajikan data pesanan makanan ke dalam tabel dan diagram memudahkan koki membaca informasi?',
      'Bagaimana langkahmu menentukan peluang suatu kejadian secara tepat?',
      'Apa contoh penerapan peluang yang pernah atau bisa kamu temui dalam kehidupan sehari-hari di rumah atau kantin?',
      'Bagaimana peran data dalam membantu pemilik restoran mengambil keputusan yang bijak?',
      'Apa strategi yang kamu gunakan saat mengerjakan soal pilihan ganda dan essay agar tidak keliru menghitung?',
      'Bagaimana perasaanmu ketika berhasil menjawab soal dengan benar dan mengumpulkan bintang di tiap level?',
      'Apa kesalahan perhitungan yang pernah kamu lakukan dan bagaimana cara memperbaikinya ke depan?',
      'Keterampilan matematika apa yang ingin terus kamu latih setelah menyelesaikan petualangan memasak ini?',
      'Tuliskan satu pesan semangat untuk dirimu sendiri sebagai Chef Matematika!'
    ];

    /* =====================================================================
       STATE APLIKASI & PENYIMPANAN LOCALSTORAGE
       ===================================================================== */
    function createDefaultState() {
      return {
        started: false,
        currentScreen: 'intro',
        student: { name: '', className: '' },
        unlockedLevel: 1,
        levelStars: { 1: 0, 2: 0, 3: 0, 4: 0, 5: 0 },
        pgCurrentIndex: 0,
        pgAnswers: {}, // index -> 'A'|'B'|'C'|'D'|'E'
        essayCurrentIndex: 0,
        essayAnswers: {}, // index -> string teks jawaban
        essayRubrics: {}, // index -> { concept: 0..2, steps: 0..2, final: 0..2 }
        reflections: {} // index -> string jawaban refleksi
      };
    }

    let appState = createDefaultState();

    function loadStateFromStorage() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return;
        const parsed = JSON.parse(raw);
        appState = {
          ...createDefaultState(),
          ...parsed,
          student: { ...createDefaultState().student, ...(parsed.student || {}) },
          levelStars: { ...createDefaultState().levelStars, ...(parsed.levelStars || {}) },
          pgAnswers: parsed.pgAnswers || {},
          essayAnswers: parsed.essayAnswers || {},
          essayRubrics: parsed.essayRubrics || {},
          reflections: parsed.reflections || {}
        };
      } catch (err) {
        console.error('Gagal memuat data dari localStorage:', err);
        appState = createDefaultState();
      }
    }

    function saveStateToStorage() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (err) {
        console.error('Gagal menyimpan data ke localStorage:', err);
      }
    }

    /* =====================================================================
       NOTIFIKASI TOAST & MODAL NAIK LEVEL
       ===================================================================== */
    function showToast(message, type = 'info') {
      const container = document.getElementById('toastContainer');
      const toast = document.createElement('div');
      const styles = {
        success: 'bg-emerald-600 text-white border-emerald-800',
        error: 'bg-red-600 text-white border-red-800',
        warning: 'bg-amber-500 text-gray-950 border-amber-700',
        info: 'bg-gray-900 text-white border-gray-700'
      };
      toast.className = `pointer-events-auto px-4 py-3 rounded-2xl border-b-4 shadow-lg text-xs sm:text-sm font-bold animate-pop ${styles[type] || styles.info}`;
      toast.textContent = message;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transition = 'opacity 0.25s ease';
        setTimeout(() => toast.remove(), 260);
      }, 2800);
    }

    function openLevelUpModal(title, desc) {
      document.getElementById('levelUpTitle').textContent = title;
      document.getElementById('levelUpDesc').textContent = desc;
      const modal = document.getElementById('levelUpModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLevelUpModal() {
      const modal = document.getElementById('levelUpModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* =====================================================================
       NAVIGASI ANTAR HALAMAN
       ===================================================================== */
    function navigateTo(screenName) {
      if (!appState.started && screenName !== 'intro') {
        showToast('Silakan isi Nama dan Kelas terlebih dahulu untuk mulai bermain!', 'warning');
        screenName = 'intro';
      }

      appState.currentScreen = screenName;
      saveStateToStorage();

      const screens = ['intro', 'menu', 'materi', 'pg', 'essay', 'refleksi', 'hasil'];
      screens.forEach((s) => {
        const el = document.getElementById(`screen-${s}`);
        if (el) {
          el.classList.toggle('hidden', s !== screenName);
        }
      });

      const navbar = document.getElementById('topNavbar');
      if (screenName === 'intro') {
        navbar.classList.add('hidden');
      } else {
        navbar.classList.remove('hidden');
        updateHeaderBadge();
        highlightActiveNav(screenName);
      }

      if (screenName === 'menu') renderMenuScreen();
      if (screenName === 'materi') renderMaterialSection();
      if (screenName === 'pg') renderPgQuestion();
      if (screenName === 'essay') renderEssayQuestion();
      if (screenName === 'refleksi') renderReflectionScreen();
      if (screenName === 'hasil') renderResultScreen();

      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function highlightActiveNav(activeScreen) {
      const navMap = {
        menu: 'nav-menu',
        materi: 'nav-materi',
        pg: 'nav-pg',
        essay: 'nav-essay',
        refleksi: 'nav-refleksi',
        hasil: 'nav-hasil'
      };
      Object.entries(navMap).forEach(([key, id]) => {
        const btn = document.getElementById(id);
        if (!btn) return;
        if (key === activeScreen) {
          btn.classList.add('ring-2', 'ring-offset-1', 'ring-orange-500', 'scale-105');
        } else {
          btn.classList.remove('ring-2', 'ring-offset-1', 'ring-orange-500', 'scale-105');
        }
      });
    }

    function updateHeaderBadge() {
      const badge = document.getElementById('headerStudentBadge');
      const totalStars = getTotalStars();
      badge.textContent = `${appState.student.name || 'Chef'} • ${appState.student.className || '-'} • ⭐ ${totalStars}/15`;
    }

    /* =====================================================================
       FORM IDENTITAS & MULAI BERMAIN
       ===================================================================== */
    function handleStartGame(event) {
      event.preventDefault();
      const nameInput = document.getElementById('studentName').value.trim();
      const classInput = document.getElementById('studentClass').value.trim();

      if (!nameInput || !classInput) {
        showToast('Mohon lengkapi Nama dan Kelas terlebih dahulu.', 'error');
        return;
      }

      appState.student.name = nameInput;
      appState.student.className = classInput;
      appState.started = true;
      saveStateToStorage();

      showToast(`Selamat datang, Chef ${nameInput}! Dapur siap dibuka.`, 'success');
      navigateTo('menu');
    }

    /* =====================================================================
       PERHITUNGAN SKOR & BINTANG LEVEL
       ===================================================================== */
    function calculatePgScore() {
      let score = 0;
      PG_QUESTIONS.forEach((q, idx) => {
        if (appState.pgAnswers[idx] === q.answer) {
          score += 2;
        }
      });
      return score; // Maksimal 40 (20 soal x 2 poin)
    }

    function calculateEssayItemScore(idx) {
      const rub = appState.essayRubrics[idx];
      if (!rub) return 0;
      const c = Number(rub.concept || 0);
      const s = Number(rub.steps || 0);
      const f = Number(rub.final || 0);
      return c + s + f; // Maksimal 6 per soal
    }

    function calculateEssayTotalScore() {
      let total = 0;
      for (let i = 0; i < ESSAY_QUESTIONS.length; i++) {
        total += calculateEssayItemScore(i);
      }
      return total; // Maksimal 60 (10 soal x 6 poin)
    }

    function getTotalStars() {
      return Object.values(appState.levelStars).reduce((acc, v) => acc + Number(v || 0), 0);
    }

    function evaluateLevelStarsAndUnlocks(triggerCelebration = true) {
      const prevUnlocked = appState.unlockedLevel;

      LEVELS_DATA.forEach((lvl) => {
        const pgCorrect = lvl.pgIndices.filter((idx) => appState.pgAnswers[idx] === PG_QUESTIONS[idx].answer).length;
        const essayEarned = lvl.essayIndices.reduce((sum, idx) => sum + calculateEssayItemScore(idx), 0);
        const essayMax = lvl.essayIndices.length * 6;
        const pgMax = lvl.pgIndices.length * 2;
        const earned = pgCorrect * 2 + essayEarned;
        const max = pgMax + essayMax;

        const ratio = max > 0 ? earned / max : 0;
        let stars = 0;
        if (ratio >= 0.85) stars = 3;
        else if (ratio >= 0.55) stars = 2;
        else if (ratio > 0) stars = 1;

        appState.levelStars[lvl.level] = stars;

        // Buka level berikutnya jika bintang >= 1 pada level ini
        if (stars >= 1 && lvl.level < 5) {
          if (appState.unlockedLevel < lvl.level + 1) {
            appState.unlockedLevel = lvl.level + 1;
          }
        }
      });

      saveStateToStorage();

      if (triggerCelebration && appState.unlockedLevel > prevUnlocked) {
        const nextLvl = LEVELS_DATA.find((l) => l.level === appState.unlockedLevel);
        if (nextLvl) {
          openLevelUpModal(
            `Naik ke Level ${nextLvl.level}!`,
            `Hebat! Misi "${nextLvl.title}" kini terbuka untuk kamu mainkan.`
          );
        }
      }
    }

    /* =====================================================================
       RENDER MENU UTAMA & 5 LEVEL PERMAINAN
       ===================================================================== */
    function renderMenuScreen() {
      evaluateLevelStarsAndUnlocks(false);

      const pgScore = calculatePgScore();
      const essayScore = calculateEssayTotalScore();
      const totalScore = pgScore + essayScore;
      const totalStars = getTotalStars();

      document.getElementById('menuWelcomeTitle').textContent = `Halo, Chef ${appState.student.name}!`;
      document.getElementById('menuStudentInfo').textContent =
        `Kelas ${appState.student.className} • Total Bintang: ⭐ ${totalStars} / 15`;

      document.getElementById('menuPgScore').textContent = `${pgScore}/40`;
      document.getElementById('menuEssayScore').textContent = `${essayScore}/60`;
      document.getElementById('menuTotalScore').textContent = `${totalScore}/100`;

      const grid = document.getElementById('levelsGrid');
      grid.innerHTML = '';

      LEVELS_DATA.forEach((lvl) => {
        const isUnlocked = lvl.level <= appState.unlockedLevel;
        const stars = appState.levelStars[lvl.level] || 0;
        const starIcons = '⭐'.repeat(stars) + '☆'.repeat(3 - stars);

        const card = document.createElement('div');
        card.className = `rounded-3xl p-5 border-2 transition flex flex-col justify-between ${
          isUnlocked
            ? 'bg-white border-amber-300 shadow-sm hover:shadow-md'
            : 'bg-gray-100/90 border-gray-200 opacity-80'
        }`;

        card.innerHTML = `
          <div class="space-y-3">
            <div class="flex items-center justify-between gap-2">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-extrabold text-white bg-gradient-to-r ${lvl.badgeBg}">
                ${isUnlocked ? `LEVEL ${lvl.level}` : `🔒 LEVEL ${lvl.level}`}
              </span>
              <span class="text-base tracking-tight" title="Bintang Level">${starIcons}</span>
            </div>

            <div class="flex items-center gap-3">
              <div class="w-12 h-12 rounded-2xl bg-amber-50 border border-amber-200 flex items-center justify-center text-2xl shrink-0">
                ${lvl.emoji}
              </div>
              <div>
                <h4 class="font-display text-lg font-bold text-gray-900 leading-snug">${lvl.title}</h4>
                <p class="text-xs text-gray-500 font-medium">
                  ${lvl.pgIndices.length} Soal PG • ${lvl.essayIndices.length} Soal Essay
                </p>
              </div>
            </div>

            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${lvl.objective}</p>
          </div>

          <div class="pt-4 mt-4 border-t border-gray-100 flex items-center gap-2">
            ${
              isUnlocked
                ? `<button onclick="startLevelMission(${lvl.level})" class="btn-game flex-1 py-2.5 px-4 rounded-2xl bg-gradient-to-b from-amber-400 to-orange-500 text-white font-bold text-xs sm:text-sm shadow-[0_4px_0_#C2410C] cursor-pointer">
                    Mulai Misi Level ${lvl.level} ▶
                   </button>`
                : `<button disabled class="flex-1 py-2.5 px-4 rounded-2xl bg-gray-200 text-gray-500 font-bold text-xs sm:text-sm cursor-not-allowed">
                    Selesaikan Level ${lvl.level - 1} Dulu
                   </button>`
            }
          </div>
        `;

        grid.appendChild(card);
      });
    }

    function startLevelMission(levelNumber) {
      const lvl = LEVELS_DATA.find((l) => l.level === levelNumber);
      if (!lvl) return;
      if (lvl.pgIndices.length > 0) {
        appState.pgCurrentIndex = lvl.pgIndices[0];
        saveStateToStorage();
      }
      navigateTo('pg');
      showToast(`Misi Level ${lvl.level} dimulai: ${lvl.title}`, 'info');
    }

    /* =====================================================================
       RENDER HALAMAN MATERI & DIAGRAM BATANG INTERAKTIF
       ===================================================================== */
    function renderMaterialSection() {
      const total = KITCHEN_MENU_DATA.reduce((sum, item) => sum + item.count, 0);
      const tbody = document.getElementById('materialTableBody');
      tbody.innerHTML = '';

      KITCHEN_MENU_DATA.forEach((item) => {
        const pct = ((item.count / total) * 100).toFixed(1);
        const tr = document.createElement('tr');
        tr.className = 'hover:bg-amber-50 transition';
        tr.innerHTML = `
          <td class="p-3 font-semibold text-gray-800">${item.emoji} ${item.name}</td>
          <td class="p-3 text-center font-bold text-gray-900">${item.count}</td>
          <td class="p-3 text-right font-semibold text-orange-700">${pct}%</td>
        `;
        tbody.appendChild(tr);
      });

      const chartContainer = document.getElementById('interactiveBarChart');
      chartContainer.innerHTML = '';
      const maxVal = Math.max(...KITCHEN_MENU_DATA.map((d) => d.count));

      KITCHEN_MENU_DATA.forEach((item) => {
        const heightPct = Math.max(18, Math.round((item.count / maxVal) * 100));
        const col = document.createElement('button');
        col.type = 'button';
        col.className = 'flex flex-col items-center justify-end h-full group focus:outline-none cursor-pointer';
        col.onclick = () => highlightChartBar(item, total);
        col.innerHTML = `
          <span class="text-xs font-extrabold text-gray-800 mb-1">${item.count}</span>
          <div class="w-full max-w-[46px] ${item.color} rounded-t-xl shadow-sm group-hover:brightness-110 transition-all duration-300" style="height:${heightPct}%"></div>
          <span class="text-[11px] font-bold text-gray-700 mt-2 truncate w-full text-center">${item.emoji} ${item.name.split(' ')[0]}</span>
        `;
        chartContainer.appendChild(col);
      });
    }

    function highlightChartBar(item, total) {
      const pct = ((item.count / total) * 100).toFixed(1);
      document.getElementById('chartHighlightInfo').innerHTML =
        `${item.emoji} <strong>${item.name}</strong>: terjual <strong>${item.count} porsi</strong> dari ${total} porsi (<strong>${pct}%</strong>).`;
    }

    /* =====================================================================
       LATIHAN 20 SOAL PILIHAN GANDA (SATU PER SATU)
       ===================================================================== */
    function renderPgQuestion() {
      const idx = appState.pgCurrentIndex;
      const q = PG_QUESTIONS[idx];
      const total = PG_QUESTIONS.length;
      const answeredCount = Object.keys(appState.pgAnswers).length;
      const currentPgScore = calculatePgScore();

      document.getElementById('pgAnsweredCount').textContent = `${answeredCount} / ${total}`;
      document.getElementById('pgCurrentScore').textContent = `${currentPgScore} / 40`;
      document.getElementById('pgQuestionNumberLabel').textContent = `Soal Nomor ${idx + 1} dari ${total}`;
      const progressPct = Math.round(((idx + 1) / total) * 100);
      document.getElementById('pgProgressPercent').textContent = `${progressPct}%`;
      document.getElementById('pgProgressBar').style.width = `${progressPct}%`;

      // Navigasi cepat nomor 1..20
      const quickNav = document.getElementById('pgQuickNav');
      quickNav.innerHTML = '';
      for (let i = 0; i < total; i++) {
        const isCurrent = i === idx;
        const userAns = appState.pgAnswers[i];
        const isCorrect = userAns === PG_QUESTIONS[i].answer;
        let btnStyle = 'bg-amber-50 text-gray-700 border-amber-200 hover:bg-amber-100';
        if (userAns) {
          btnStyle = isCorrect
            ? 'bg-emerald-500 text-white border-emerald-600'
            : 'bg-rose-500 text-white border-rose-600';
        }
        if (isCurrent) {
          btnStyle += ' ring-2 ring-offset-1 ring-orange-500 font-extrabold';
        }

        const b = document.createElement('button');
        b.type = 'button';
        b.className = `w-8 h-8 rounded-xl text-xs font-bold border transition cursor-pointer ${btnStyle}`;
        b.textContent = i + 1;
        b.onclick = () => {
          appState.pgCurrentIndex = i;
          saveStateToStorage();
          renderPgQuestion();
        };
        quickNav.appendChild(b);
      }

      // Isi teks soal & tabel data jika ada
      document.getElementById('pgTopicBadge').textContent = q.topic;
      document.getElementById('pgQuestionText').textContent = `${idx + 1}. ${q.question}`;

      const extraBox = document.getElementById('pgExtraDataBox');
      if (q.tableHtml) {
        extraBox.innerHTML = q.tableHtml;
        extraBox.classList.remove('hidden');
      } else {
        extraBox.innerHTML = '';
        extraBox.classList.add('hidden');
      }

      // Render opsi A - E
      const letters = ['A', 'B', 'C', 'D', 'E'];
      const optionsContainer = document.getElementById('pgOptionsContainer');
      optionsContainer.innerHTML = '';
      const selectedLetter = appState.pgAnswers[idx];

      q.options.forEach((optText, oIdx) => {
        const letter = letters[oIdx];
        const btn = document.createElement('button');
        btn.type = 'button';

        let stateClass = 'bg-amber-50/50 hover:bg-amber-100/80 border-amber-200 text-gray-800';
        if (selectedLetter) {
          if (letter === q.answer) {
            stateClass = 'bg-emerald-100 border-emerald-500 text-emerald-950 ring-2 ring-emerald-300';
          } else if (letter === selectedLetter && letter !== q.answer) {
            stateClass = 'bg-rose-100 border-rose-500 text-rose-950';
          } else {
            stateClass = 'bg-gray-50 border-gray-200 text-gray-500';
          }
        }

        btn.className = `btn-game w-full text-left p-3.5 sm:p-4 rounded-2xl border-2 flex items-center gap-3.5 transition cursor-pointer ${stateClass}`;
        btn.onclick = () => handleSelectPgOption(idx, letter);
        btn.innerHTML = `
          <span class="w-8 h-8 rounded-xl font-display font-bold text-sm flex items-center justify-center shrink-0 bg-white border border-current">
            ${letter}
          </span>
          <span class="text-sm sm:text-base font-semibold leading-snug">${optText}</span>
        `;
        optionsContainer.appendChild(btn);
      });

      // Tampilkan pembahasan singkat jika sudah dijawab
      renderPgFeedback(idx);

      // Atur tombol Sebelumnya & Selanjutnya
      document.getElementById('pgPrevBtn').disabled = idx === 0;
      const nextBtn = document.getElementById('pgNextBtn');
      if (idx === total - 1) {
        nextBtn.textContent = 'Lanjut ke Soal Essay →';
      } else {
        nextBtn.textContent = 'Selanjutnya →';
      }
    }

    function handleSelectPgOption(qIdx, letter) {
      appState.pgAnswers[qIdx] = letter;
      evaluateLevelStarsAndUnlocks(true);
      saveStateToStorage();

      const q = PG_QUESTIONS[qIdx];
      const card = document.getElementById('pgQuestionCard');
      card.classList.remove('animate-pop', 'animate-wiggle');
      void card.offsetWidth;

      if (letter === q.answer) {
        card.classList.add('animate-pop');
        showToast('Mantap Chef! Jawaban benar (+2 poin) 🎉', 'success');
      } else {
        card.classList.add('animate-wiggle');
        showToast(`Jawabanmu ${letter}. Cek pembahasan singkat di bawah ya!`, 'warning');
      }

      renderPgQuestion();
    }

    function renderPgFeedback(qIdx) {
      const box = document.getElementById('pgFeedbackBox');
      const selected = appState.pgAnswers[qIdx];
      if (!selected) {
        box.classList.add('hidden');
        box.innerHTML = '';
        return;
      }

      const q = PG_QUESTIONS[qIdx];
      const isCorrect = selected === q.answer;
      box.classList.remove('hidden');
      box.className = `rounded-2xl p-4 sm:p-5 border-2 animate-pop ${
        isCorrect
          ? 'bg-emerald-50 border-emerald-400 text-emerald-950'
          : 'bg-amber-50 border-amber-400 text-amber-950'
      }`;

      box.innerHTML = `
        <div class="flex items-center gap-2 font-display font-bold text-base sm:text-lg mb-1">
          <span>${isCorrect ? '✅ Jawaban Benar! (+2 Poin)' : `💡 Kunci Jawaban: ${q.answer}`}</span>
        </div>
        <p class="text-xs sm:text-sm leading-relaxed">
          <strong>Pembahasan:</strong> ${q.explanation}
        </p>
      `;
    }

    function changePgQuestion(delta) {
      const nextIdx = appState.pgCurrentIndex + delta;
      if (nextIdx < 0) return;
      if (nextIdx >= PG_QUESTIONS.length) {
        navigateTo('essay');
        return;
      }
      appState.pgCurrentIndex = nextIdx;
      saveStateToStorage();
      renderPgQuestion();
    }

    /* =====================================================================
       LATIHAN 10 SOAL ESSAY & RUBRIK PENILAIAN (0-2 POIN × 3 ASPEK)
       ===================================================================== */
    function renderEssayQuestion() {
      const idx = appState.essayCurrentIndex;
      const q = ESSAY_QUESTIONS[idx];
      const total = ESSAY_QUESTIONS.length;

      const answeredCount = Object.values(appState.essayAnswers).filter(
        (val) => typeof val === 'string' && val.trim().length > 0
      ).length;
      const currentEssayScore = calculateEssayTotalScore();

      document.getElementById('essayAnsweredCount').textContent = `${answeredCount} / ${total}`;
      document.getElementById('essayCurrentScore').textContent = `${currentEssayScore} / 60`;
      document.getElementById('essayQuestionNumberLabel').textContent = `Soal Essay Nomor ${idx + 1} dari ${total}`;
      const pct = Math.round(((idx + 1) / total) * 100);
      document.getElementById('essayProgressPercent').textContent = `${pct}%`;
      document.getElementById('essayProgressBar').style.width = `${pct}%`;

      // Navigasi cepat 1..10
      const quickNav = document.getElementById('essayQuickNav');
      quickNav.innerHTML = '';
      for (let i = 0; i < total; i++) {
        const hasText = typeof appState.essayAnswers[i] === 'string' && appState.essayAnswers[i].trim().length > 0;
        const itemPts = calculateEssayItemScore(i);
        let style = 'bg-sky-50 text-gray-700 border-sky-200 hover:bg-sky-100';
        if (hasText || itemPts > 0) {
          style = 'bg-sky-500 text-white border-sky-600';
        }
        if (i === idx) {
          style += ' ring-2 ring-offset-1 ring-blue-600 font-extrabold';
        }
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = `w-8 h-8 rounded-xl text-xs font-bold border transition cursor-pointer ${style}`;
        btn.textContent = i + 1;
        btn.onclick = () => {
          appState.essayCurrentIndex = i;
          saveStateToStorage();
          renderEssayQuestion();
        };
        quickNav.appendChild(btn);
      }

      document.getElementById('essayTopicBadge').textContent = q.topic;
      document.getElementById('essayQuestionText').textContent = `${idx + 1}. ${q.question}`;
      document.getElementById('essayAnswerInput').value = appState.essayAnswers[idx] || '';
      document.getElementById('essayGuideText').textContent = q.guide;
      document.getElementById('essayGuideBox').classList.add('hidden');

      renderRubricButtons(idx);

      document.getElementById('essayPrevBtn').disabled = idx === 0;
      const nextBtn = document.getElementById('essayNextBtn');
      nextBtn.textContent = idx === total - 1 ? 'Lanjut ke Refleksi →' : 'Selanjutnya →';
    }

    function saveEssayAnswerText() {
      const idx = appState.essayCurrentIndex;
      const text = document.getElementById('essayAnswerInput').value;
      appState.essayAnswers[idx] = text;
      saveStateToStorage();

      const answeredCount = Object.values(appState.essayAnswers).filter(
        (val) => typeof val === 'string' && val.trim().length > 0
      ).length;
      document.getElementById('essayAnsweredCount').textContent = `${answeredCount} / ${ESSAY_QUESTIONS.length}`;
      document.getElementById('essaySaveStatus').textContent = '✅ Tersimpan otomatis ke perangkat';
    }

    function toggleEssayGuide() {
      document.getElementById('essayGuideBox').classList.toggle('hidden');
    }

    function setRubricScore(aspect, value) {
      const idx = appState.essayCurrentIndex;
      if (!appState.essayRubrics[idx]) {
        appState.essayRubrics[idx] = { concept: 0, steps: 0, final: 0 };
      }
      appState.essayRubrics[idx][aspect] = Number(value);
      evaluateLevelStarsAndUnlocks(true);
      saveStateToStorage();
      renderRubricButtons(idx);
      document.getElementById('essayCurrentScore').textContent = `${calculateEssayTotalScore()} / 60`;
      showToast('Nilai rubrik essay diperbarui!', 'success');
    }

    function renderRubricButtons(idx) {
      const rub = appState.essayRubrics[idx] || { concept: 0, steps: 0, final: 0 };
      const itemTotal = calculateEssayItemScore(idx);
      document.getElementById('essayItemScoreBadge').textContent = `Nilai Soal Ini: ${itemTotal} / 6`;

      ['concept', 'steps', 'final'].forEach((aspect) => {
        const activeVal = Number(rub[aspect] || 0);
        [0, 1, 2].forEach((val) => {
          const btn = document.querySelector(`[data-rubric="${aspect}-${val}"]`);
          if (!btn) return;
          if (val === activeVal) {
            btn.className = 'rubric-btn flex-1 py-2 rounded-lg font-extrabold text-xs border bg-amber-500 text-white border-amber-700 shadow-xs';
          } else {
            btn.className = 'rubric-btn flex-1 py-2 rounded-lg font-bold text-xs border bg-amber-50 text-gray-700 border-amber-200 hover:bg-amber-100';
          }
        });
      });
    }

    function changeEssayQuestion(delta) {
      const nextIdx = appState.essayCurrentIndex + delta;
      if (nextIdx < 0) return;
      if (nextIdx >= ESSAY_QUESTIONS.length) {
        navigateTo('refleksi');
        return;
      }
      appState.essayCurrentIndex = nextIdx;
      saveStateToStorage();
      renderEssayQuestion();
    }

    /* =====================================================================
       HALAMAN 12 PERTANYAAN REFLEKSI
       ===================================================================== */
    function renderReflectionScreen() {
      const list = document.getElementById('reflectionList');
      list.innerHTML = '';

      let filled = 0;
      REFLECTION_QUESTIONS.forEach((qText, idx) => {
        const val = appState.reflections[idx] || '';
        if (val.trim().length > 0) filled++;

        const card = document.createElement('div');
        card.className = 'bg-white rounded-2xl border-2 border-purple-200 p-4 sm:p-5 shadow-xs space-y-2.5';
        card.innerHTML = `
          <label for="refl-${idx}" class="block text-xs sm:text-sm font-bold text-gray-800 leading-snug">
            <span class="inline-block bg-purple-100 text-purple-800 px-2 py-0.5 rounded-lg mr-1.5">Refleksi ${idx + 1}</span>
            ${qText}
          </label>
          <textarea
            id="refl-${idx}"
            rows="3"
            placeholder="Tulis refleksimu di sini..."
            class="w-full p-3 rounded-xl border border-purple-200 focus:border-purple-500 focus:ring-2 focus:ring-purple-100 outline-none text-xs sm:text-sm transition"
          >${val}</textarea>
        `;

        const textarea = card.querySelector('textarea');
        textarea.addEventListener('input', (e) => {
          appState.reflections[idx] = e.target.value;
          saveStateToStorage();
          updateReflectionCountBadge();
        });

        list.appendChild(card);
      });

      document.getElementById('reflectionAnsweredBadge').textContent = `Terisi: ${filled} / ${REFLECTION_QUESTIONS.length}`;
    }

    function updateReflectionCountBadge() {
      const filled = Object.values(appState.reflections).filter(
        (v) => typeof v === 'string' && v.trim().length > 0
      ).length;
      const badge = document.getElementById('reflectionAnsweredBadge');
      if (badge) {
        badge.textContent = `Terisi: ${filled} / ${REFLECTION_QUESTIONS.length}`;
      }
    }

    /* =====================================================================
       HALAMAN HASIL AKHIR, PREDIKAT, CETAK & ULANGI PERMAINAN
       ===================================================================== */
    function getPredicateInfo(totalScore) {
      if (totalScore >= 90) {
        return {
          title: 'Master Chef Matematika',
          emoji: '👑👨‍🍳',
          desc: 'Luar biasa! Kamu menguasai analisis data dan peluang seperti koki kepala bintang lima.'
        };
      }
      if (totalScore >= 80) {
        return {
          title: 'Chef Hebat',
          emoji: '🥇🍳',
          desc: 'Hebat sekali! Hidangan analisis data dan peluangmu sudah sangat matang dan akurat.'
        };
      }
      if (totalScore >= 70) {
        return {
          title: 'Chef Berkembang',
          emoji: '🥈🥗',
          desc: 'Bagus! Terus latih ketelitian perhitungan mean, median, modus, dan peluang agar semakin mantap.'
        };
      }
      return {
        title: 'Perlu Berlatih Lagi',
        emoji: '🌱🍲',
        desc: 'Jangan menyerah! Pelajari kembali materi dan coba kerjakan ulang soal-soal misi memasak.'
      };
    }

    function renderResultScreen() {
      const pgScore = calculatePgScore();
      const essayScore = calculateEssayTotalScore();
      const totalScore = pgScore + essayScore;
      const pred = getPredicateInfo(totalScore);

      document.getElementById('resStudentName').textContent = appState.student.name || '-';
      document.getElementById('resStudentClass').textContent = appState.student.className || '-';
      document.getElementById('resPgScore').textContent = `${pgScore}`;
      document.getElementById('resEssayScore').textContent = `${essayScore}`;
      document.getElementById('resTotalScore').textContent = `${totalScore}`;
      document.getElementById('resPredicate').textContent = pred.title;
      document.getElementById('resPredicateDesc').textContent = pred.desc;
      document.getElementById('resultBadgeEmoji').textContent = pred.emoji;

      // Siapkan ringkasan refleksi untuk mode cetak
      const printReflBox = document.getElementById('printReflectionContent');
      printReflBox.innerHTML = '';
      REFLECTION_QUESTIONS.forEach((qText, idx) => {
        const ans = (appState.reflections[idx] || '').trim() || '(Belum diisi)';
        const p = document.createElement('p');
        p.innerHTML = `<strong>${idx + 1}. ${qText}</strong> → ${ans}`;
        printReflBox.appendChild(p);
      });
    }

    function printResultPage() {
      document.getElementById('printReflectionSummary').classList.remove('hidden');
      window.print();
      setTimeout(() => {
        document.getElementById('printReflectionSummary').classList.add('hidden');
      }, 500);
    }

    function repeatGameConfirm() {
      // Reset seluruh progres permainan & mulai dari awal dengan tetap menjaga form terbuka
      appState = createDefaultState();
      saveStateToStorage();
      document.getElementById('studentName').value = '';
      document.getElementById('studentClass').value = '';
      document.getElementById('savedProgressNotice').classList.add('hidden');
      showToast('Permainan diulang dari awal. Silakan isi identitas baru!', 'info');
      navigateTo('intro');
    }

    function resetAllProgress() {
      localStorage.removeItem(STORAGE_KEY);
      appState = createDefaultState();
      document.getElementById('studentName').value = '';
      document.getElementById('studentClass').value = '';
      document.getElementById('savedProgressNotice').classList.add('hidden');
      showToast('Data progres tersimpan telah dihapus.', 'info');
    }

    /* =====================================================================
       INISIALISASI AWAL SAAT HALAMAN DIMUAT
       ===================================================================== */
    window.addEventListener('DOMContentLoaded', () => {
      loadStateFromStorage();

      if (appState.student.name) {
        document.getElementById('studentName').value = appState.student.name;
      }
      if (appState.student.className) {
        document.getElementById('studentClass').value = appState.student.className;
      }

      const hasAnyProgress =
        appState.started ||
        Object.keys(appState.pgAnswers).length > 0 ||
        Object.keys(appState.essayAnswers).length > 0 ||
        Object.keys(appState.reflections).length > 0;

      if (hasAnyProgress) {
        document.getElementById('savedProgressNotice').classList.remove('hidden');
      }

      renderMaterialSection();

      if (appState.started && appState.currentScreen && appState.currentScreen !== 'intro') {
        navigateTo(appState.currentScreen);
      } else {
        navigateTo('intro');
      }
    });
  </script>
</body>
</html>
```
