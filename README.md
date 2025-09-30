<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu Atomic Habits?", "id": "Kebiasaan Kecil Konsisten." },
  { "en": "Siapa Penulis Atomic Habits?", "id": "James Clear." },
  { "en": "Apa Hukum Perubahan Perilaku Pertama?", "id": "Menjadikannya Terlihat." },
  { "en": "Apa Hukum Perubahan Perilaku Kedua?", "id": "Menjadikannya Menarik." },
  { "en": "Apa Hukum Perubahan Perilaku Ketiga?", "id": "Menjadikannya Mudah." },
  { "en": "Apa Hukum Perubahan Perilaku Keempat?", "id": "Menjadikannya Memuaskan." },
  { "en": "Apa Kebalikan Hukum Pertama?", "id": "Menjadikannya Tak Terlihat." },
  { "en": "Apa Kebalikan Hukum Kedua?", "id": "Menjadikannya Tak Menarik." },
  { "en": "Apa Kebalikan Hukum Ketiga?", "id": "Menjadikannya Sulit." },
  { "en": "Apa Kebalikan Hukum Keempat?", "id": "Menjadikannya Mengecewakan." },
  { "en": "Perbaikan Kecil Hasilkan Apa?", "id": "Hasil Luar Biasa." },
  { "en": "Apa Fokus Utama Buku Ini?", "id": "Sistem Bukan Tujuan." },
  { "en": "Bagaimana Cara Membangun Kebiasaan?", "id": "Mulai Dari Kecil." },
  { "en": "Identitas Berbasis Apa Yang Efektif?", "id": "Hasil Yang Diinginkan." },
  { "en": "Apa Itu Penumpukan Kebiasaan?", "id": "Menambahkan Kebiasaan Baru." },
  { "en": "Lingkungan Penting Untuk Apa?", "id": "Membentuk Perilaku." },
  { "en": "Apa Itu Godaan Bundling?", "id": "Menggabungkan Keinginan Kebiasaan." },
  { "en": "Peran Keluarga Dan Teman?", "id": "Mempengaruhi Kebiasaan Kita." },
  { "en": "Bagaimana Menghentikan Kebiasaan Buruk?", "id": "Mengurangi Paparan Pemicu." },
  { "en": "Apa Kunci Menguasai Kebiasaan?", "id": "Pengulangan Bukan Kesempurnaan." },
  { "en": "Apa Itu Aturan Dua Menit?", "id": "Mulai Kebiasaan Baru." },
  { "en": "Bagaimana Membuat Kebiasaan Baik Tak Terhindarkan?", "id": "Otomatisasi Pilihan Baik." },
  { "en": "Apa Itu Perangkat Komitmen?", "id": "Pilihan Masa Depan." },
  { "en": "Apa Aturan Utama Perubahan Perilaku?", "id": "Jadikan Kepuasan Segera." },
  { "en": "Bagaimana Cara Tetap Termotivasi?", "id": "Melacak Kemajuan Anda." },
  { "en": "Apa Itu Akuntabilitas Publik?", "id": "Meningkatkan Peluang Sukses." },
  { "en": "Apa Itu Dataran Tinggi Potensi Laten?", "id": "Masa Penundaan Hasil." },
  { "en": "Lupakan Tujuan, Fokus Pada Apa?", "id": "Sistem Anda." },
  { "en": "Sistem Adalah Tentang Apa?", "id": "Proses Yang Diikuti." },
  { "en": "Tiga Lapisan Perubahan Perilaku?", "id": "Hasil, Proses, Identitas." },
  { "en": "Perubahan Paling Mendalam Terjadi Dimana?", "id": "Tingkat Identitas." },
  { "en": "Dua Langkah Mengubah Identitas?", "id": "Putuskan, Buktikan Sendiri." },
  { "en": "Apa Proses Empat Langkah Kebiasaan?", "id": "Petunjuk, Keinginan, Respon, Ganjaran." },
  { "en": "Apa Itu Petunjuk (Cue)?", "id": "Pemicu Otak Anda." },
  { "en": "Apa Itu Keinginan (Craving)?", "id": "Kekuatan Motivasi Kebiasaan." },
  { "en": "Apa Itu Respon (Response)?", "id": "Kebiasaan Yang Dilakukan." },
  { "en": "Apa Itu Ganjaran (Reward)?", "id": "Tujuan Akhir Kebiasaan." },
  { "en": "Bagaimana Cara Membuat Petunjuk Terlihat?", "id": "Desain Lingkungan Anda." },
  { "en": "Apa Itu Niat Implementasi?", "id": "Rencana Kapan Dimana." },
  { "en": "Formula Niat Implementasi Adalah?", "id": "Saya Akan [Perilaku]." },
  { "en": "Formula Penumpukan Kebiasaan Adalah?", "id": "Setelah [Kebiasaan Sekarang]." },
  { "en": "Manusia Adalah Makhluk Apa?", "id": "Makhluk Visual." },
  { "en": "Lingkungan Adalah Tangan Apa?", "id": "Tangan Tak Terlihat." },
  { "en": "Rahasia Pengendalian Diri Adalah?", "id": "Tidak Menggunakannya." },
  { "en": "Bagaimana Membuat Kebiasaan Menarik?", "id": "Gunakan Godaan Bundling." },
  { "en": "Perilaku Menarik Cenderung Dianggap?", "id": "Lebih Mungkin Dilakukan." },
  { "en": "Apa Itu Dopamin?", "id": "Neurotransmitter Rasa Senang." },
  { "en": "Dopamin Dilepaskan Saat Apa?", "id": "Mengantisipasi Ganjaran." },
  { "en": "Formula Godaan Bundling Adalah?", "id": "Setelah [Kebiasaan Dibutuhkan]." },
  { "en": "Kita Cenderung Mengadopsi Kebiasaan Siapa?", "id": "Orang-Orang Sekitar Kita." },
  { "en": "Tiga Kelompok Sosial Yang Mempengaruhi?", "id": "Yang Dekat, Banyak, Kuat." },
  { "en": "Bagaimana Mengubah Asosiasi Negatif?", "id": "Bingkai Ulang Pikiran." },
  { "en": "Cara Membuat Kebiasaan Mudah?", "id": "Mengurangi Gesekan." },
  { "en": "Energi Paling Berharga Adalah?", "id": "Fokus Dan Usaha." },
  { "en": "Apa Itu Hukum Upaya Terkecil?", "id": "Pilih Opsi Termudah." },
  { "en": "Mempersiapkan Lingkungan Untuk Apa?", "id": "Tindakan Masa Depan." },
  { "en": "Momen Menentukan Membentuk Apa?", "id": "Opsi Yang Tersedia." },
  { "en": "Bagaimana Mengunci Perilaku Masa Depan?", "id": "Gunakan Perangkat Komitmen." },
  { "en": "Otomatisasi Kebiasaan Mengandalkan Apa?", "id": "Teknologi Dan Keputusan." },
  { "en": "Aturan Dua Menit Mengatasi Apa?", "id": "Penundaan Dan Kemalasan." },
  { "en": "Kebiasaan Harus Ditetapkan Sebelum Apa?", "id": "Dapat Ditingkatkan." },
  { "en": "Cara Membuat Kebiasaan Buruk Sulit?", "id": "Meningkatkan Gesekan." },
  { "en": "Kepuasan Segera Penting Untuk Apa?", "id": "Mengulangi Suatu Perilaku." },
  { "en": "Otak Manusia Memprioritaskan Apa?", "id": "Ganjaran Saat Ini." },
  { "en": "Cara Memberi Ganjaran Segera?", "id": "Penguatan Kebiasaan Baik." },
  { "en": "Bagaimana Melacak Kebiasaan Anda?", "id": "Gunakan Kalender Atau Jurnal." },
  { "en": "Jangan Pernah Melewatkan Berapa Kali?", "id": "Dua Kali Berturut-Turut." },
  { "en": "Kontrak Kebiasaan Membuat Apa?", "id": "Konsekuensi Sosial." },
  { "en": "Siapa Mitra Akuntabilitas?", "id": "Seseorang Yang Mengawasi." },
  { "en": "Apa Itu Zona Goldilocks?", "id": "Tantangan Yang Tepat." },
  { "en": "Motivasi Puncak Terjadi Kapan?", "id": "Tugas Yang Tepat." },
  { "en": "Kebosanan Adalah Musuh Terbesar?", "id": "Pengembangan Diri." },
  { "en": "Profesional Bertahan Pada Apa?", "id": "Jadwal, Bukan Motivasi." },
  { "en": "Bagaimana Meninjau Kemajuan Anda?", "id": "Refleksi Dan Peninjauan." },
  { "en": "Identitas Anda Muncul Dari?", "id": "Kebiasaan Anda." },
  { "en": "Setiap Tindakan Adalah Suara Untuk?", "id": "Tipe Orang Anda." },
  { "en": "Apa Itu Efek Compounding?", "id": "Pertumbuhan Eksponensial Kecil." },
  { "en": "Mengapa Sulit Membangun Kebiasaan?", "id": "Hasilnya Tertunda." },
  { "en": "Pemenang Dan Pecundang Punya Apa?", "id": "Tujuan Yang Sama." },
  { "en": "Apa Yang Membedakan Mereka?", "id": "Sistem Yang Mereka Miliki." },
  { "en": "Tujuan Baik Untuk Apa?", "id": "Menetapkan Arah." },
  { "en": "Sistem Baik Untuk Apa?", "id": "Membuat Kemajuan." },
  { "en": "Anda Tidak Naik Ke Level?", "id": "Tujuan Anda." },
  { "en": "Anda Jatuh Ke Level?", "id": "Sistem Anda." },
  { "en": "Fokus Pada Menjadi Berapa Persen?", "id": "Satu Persen Lebih Baik." },
  { "en": "Perubahan Sejati Adalah Perubahan Apa?", "id": "Perubahan Identitas." },
  { "en": "Kebiasaan Adalah Jalan Pintas Mental?", "id": "Belajar Dari Pengalaman." },
  { "en": "Masalah Terbesar Dalam Perubahan?", "id": "Konflik Identitas." },
  { "en": "Lingkungan Adalah Faktor Paling Kuat?", "id": "Pengaruh Perilaku Manusia." },
  { "en": "Bagaimana Otak Menghemat Energi?", "id": "Mengandalkan Kebiasaan." },
  { "en": "Petunjuk Paling Umum Adalah?", "id": "Waktu Dan Lokasi." },
  { "en": "Disiplin Diri Adalah Jangka Apa?", "id": "Jangka Pendek." },
  { "en": "Desain Lingkungan Adalah Jangka Apa?", "id": "Jangka Panjang." },
  { "en": "Kita Meniru Kebiasaan Karena Apa?", "id": "Rasa Ingin Diterima." },
  { "en": "Apa Prediktor Perilaku Terbaik?", "id": "Antisipasi Dan Harapan." },
  { "en": "Setiap Kebiasaan Dimulai Dengan Apa?", "id": "Sebuah Keputusan." },
  { "en": "Momen Paling Efektif Membentuk Kebiasaan?", "id": "Tepat Sebelum Dimulai." },
  { "en": "Kunci Untuk Mencapai Keunggulan?", "id": "Konsistensi Jangka Panjang." },
  { "en": "Apa Itu Gerbang Kebiasaan?", "id": "Tindakan Awal Kecil." },
  { "en": "Apa Itu Efek Pemenang?", "id": "Rasa Percaya Diri." },
  { "en": "Bagaimana Membuat Ganjaran Memuaskan?", "id": "Berikan Segera." },
  { "en": "Mengapa Pelacakan Kebiasaan Efektif?", "id": "Memberi Bukti Visual." },
  { "en": "Pelacakan Kebiasaan Menciptakan Apa?", "id": "Rantai Tak Terputus." },
  { "en": "Apa Efek Samping Pelacakan?", "id": "Bisa Menjadi Beban." },
  { "en": "Bagaimana Jika Rantai Putus?", "id": "Segera Mulai Lagi." },
  { "en": "Gen Mempengaruhi Apa Saja?", "id": "Kecenderungan Dan Bakat." },
  { "en": "Pilih Kebiasaan Yang Sesuai?", "id": "Sifat Alami Anda." },
  { "en": "Di Mana Keberhasilan Paling Mudah?", "id": "Area Kekuatan Anda." },
  { "en": "Apa Yang Membuat Tetap Terlibat?", "id": "Tantangan Tingkat Optimal." },
  { "en": "Variabilitas Ganjaran Meningkatkan Apa?", "id": "Keinginan Dan Minat." },
  { "en": "Kelemahan Terbesar Kebiasaan Baik?", "id": "Hasilnya Butuh Waktu." },
  { "en": "Kelemahan Terbesar Kebiasaan Buruk?", "id": "Konsekuensi Jangka Panjang." },
  { "en": "Apa Itu Tinjauan Tahunan?", "id": "Merefleksikan Tahun Lalu." },
  { "en": "Apa Itu Laporan Integritas?", "id": "Menjaga Nilai Diri." },
  { "en": "Bagaimana Kebiasaan Membentuk Identitas?", "id": "Melalui Bukti Tindakan." },
  { "en": "Apa Kekuatan Umpan Balik?", "id": "Mengarahkan Perilaku Anda." },
  { "en": "Manusia Pandai Dalam Hal Apa?", "id": "Mengingat Yang Belum Selesai." },
  { "en": "Kepuasan Adalah Sinyal Untuk?", "id": "Mengulangi Tindakan Itu." },
  { "en": "Bagaimana Cara Mengotomatiskan Kebiasaan?", "id": "Gunakan Teknologi." },
  { "en": "Apa Itu Titik Pilihan?", "id": "Momen Yang Menentukan." },
  { "en": "Bagaimana Lingkungan Membentuk Perilaku?", "id": "Melalui Pemicu Visual." },
  { "en": "Apa Itu Penambahan Gesekan?", "id": "Membuat Kebiasaan Sulit." },
  { "en": "Apa Itu Pengurangan Gesekan?", "id": "Membuat Kebiasaan Mudah." },
  { "en": "Repetisi Adalah Ibu Dari?", "id": "Semua Keterampilan." },
  { "en": "Seberapa Sering Harus Latihan?", "id": "Cukup Untuk Kemajuan." },
  { "en": "Mengapa Motivasi Berkurang?", "id": "Setelah Mencapai Puncak." },
  { "en": "Bagaimana Tetap Fokus Saat Bosan?", "id": "Jatuh Cinta Kebosanan." },
  { "en": "Apa Itu Penguasaan Sejati?", "id": "Proses Tanpa Akhir." },
  { "en": "Identitas Bisa Menghambat Apa?", "id": "Pertumbuhan Diri Anda." },
  { "en": "Bagaimana Menghindari Kepuasan Diri?", "id": "Tetap Terbuka Belajar." },
  { "en": "Apa Itu Keuntungan Agregat Marginal?", "id": "Peningkatan Kecil Terakumulasi." },
  { "en": "Satu Persen Lebih Baik Setiap Hari?", "id": "Hasilnya Sangat Besar." },
  { "en": "Satu Persen Lebih Buruk Setiap Hari?", "id": "Menuju Titik Nol." },
  { "en": "Kebiasaan Adalah Bunga Majemuk Dari?", "id": "Peningkatan Diri." },
  { "en": "Hasil Adalah Ukuran Tertinggal Dari?", "id": "Kebiasaan Anda." },
  { "en": "Kekayaan Adalah Ukuran Tertinggal Dari?", "id": "Kebiasaan Finansial Anda." },
  { "en": "Pengetahuan Adalah Ukuran Tertinggal Dari?", "id": "Kebiasaan Belajar Anda." },
  { "en": "Kesehatan Adalah Ukuran Tertinggal Dari?", "id": "Kebiasaan Sehat Anda." },
  { "en": "Apa Terobosan Itu Sebenarnya?", "id": "Hasil Banyak Tindakan." },
  { "en": "Fokus Utama Harus Di Mana?", "id": "Lintasan Bukan Hasil." },
  { "en": "Tujuan Memberikan Apa?", "id": "Arah Jangka Pendek." },
  { "en": "Sistem Memberikan Apa?", "id": "Hasil Jangka Panjang." },
  { "en": "Masalah Dengan Sistem Tujuan?", "id": "Kebahagiaan Yang Tertunda." },
  { "en": "Kebiasaan Berbasis Identitas Berfokus Pada?", "id": "Ingin Menjadi Siapa." },
  { "en": "Tujuan Anda Bukanlah Membaca Buku?", "id": "Tujuan Menjadi Pembaca." },
  { "en": "Tujuan Bukan Lari Maraton?", "id": "Tujuan Menjadi Pelari." },
  { "en": "Bagaimana Otak Belajar Dan Mengingat?", "id": "Melalui Pengulangan." },
  { "en": "Apa Itu Lingkaran Kebiasaan?", "id": "Petunjuk, Keinginan, Respon, Ganjaran." },
  { "en": "Ganjaran Mengajarkan Otak Tentang?", "id": "Tindakan Yang Berguna." },
  { "en": "Bagaimana Hukum Perilaku Bekerja?", "id": "Sebagai Kerangka Kerja." },
  { "en": "Apa Itu Papan Skor Kebiasaan?", "id": "Catatan Kebiasaan Harian." },
  { "en": "Mengapa Menunjuk Dan Menyebut Efektif?", "id": "Meningkatkan Kesadaran Diri." },
  { "en": "Kapan Kebiasaan Buruk Terjadi?", "id": "Secara Otomatis." },
  { "en": "Kapan Waktu Terbaik Memulai Kebiasaan?", "id": "Awal Yang Baru." },
  { "en": "Pemicu Kebiasaan Seringkali Sangat?", "id": "Spesifik Dan Tersembunyi." },
  { "en": "Apa Hubungan Konteks Dan Perilaku?", "id": "Perilaku Tergantung Konteks." },
  { "en": "Lebih Mudah Mengubah Apa?", "id": "Lingkungan Anda." },
  { "en": "Bagaimana Mengantisipasi Ganjaran Itu Kuat?", "id": "Memicu Aksi Kita." },
  { "en": "Kita Tidak Menginginkan Kebiasaan Itu?", "id": "Kita Inginkan Hasilnya." },
  { "en": "Gabungkan Sesuatu Yang Anda Inginkan?", "id": "Dengan Yang Dibutuhkan." },
  { "en": "Budaya Normal Menentukan Apa?", "id": "Perilaku Yang Dianggap Normal." },
  { "en": "Bagaimana Mengatasi Kebiasaan Buruk Keluarga?", "id": "Bergabung Budaya Positif." },
  { "en": "Penyebab Mendasar Kebiasaan Buruk?", "id": "Mengatasi Stres Negatif." },
  { "en": "Buat Ritual Motivasi Untuk?", "id": "Sesuatu Yang Anda Nikmati." },
  { "en": "Kita Lebih Suka Jalan Yang?", "id": "Paling Sedikit Usaha." },
  { "en": "Ciptakan Lingkungan Dimana Melakukan?", "id": "Hal Benar Mudah." },
  { "en": "Bagaimana Menstandarkan Sebelum Mengoptimalkan?", "id": "Fokus Pada Pengulangan." },
  { "en": "Aturan Dua Menit Berfungsi Sebagai?", "id": "Gerbang Kebiasaan." },
  { "en": "Apa Itu Penambahan Langkah?", "id": "Membuat Kebiasaan Lebih Sulit." },
  { "en": "Bagaimana Menggunakan Perangkat Komitmen?", "id": "Mengunci Pilihan Baik." },
  { "en": "Puas Dengan Hasil Membuat?", "id": "Kita Mau Mengulanginya." },
  { "en": "Apa Yang Otak Manusia Cari?", "id": "Kepuasan Dan Kesenangan." },
  { "en": "Bagaimana Menikmati Kebiasaan Sulit?", "id": "Fokus Pada Manfaatnya." },
  { "en": "Apa Cara Sederhana Melacak?", "id": "Gunakan Penjepit Kertas." },
  { "en": "Jangan Biarkan Pelacakan Menjadi?", "id": "Tujuan Utama Anda." },
  { "en": "Pelacakan Membantu Menjaga Apa?", "id": "Kejujuran Diri Sendiri." },
  { "en": "Kebiasaan Buruk Punya Biaya Apa?", "id": "Biaya Jangka Panjang." },
  { "en": "Kebiasaan Baik Memiliki Nilai?", "id": "Nilai Jangka Panjang." },
  { "en": "Bagaimana Gen Membuka Peluang?", "id": "Bukan Menutupnya." },
  { "en": "Apa Itu Teori Jelajahi/Eksploitasi?", "id": "Mencari Dan Mengoptimalkan." },
  { "en": "Kunci Motivasi Puncak Adalah?", "id": "Tantangan Yang Bisa Dikelola." },
  { "en": "Mengapa Kita Suka Kemenangan Kecil?", "id": "Memberi Rasa Kemajuan." },
  { "en": "Bagaimana Pengukuran Mempengaruhi Perilaku?", "id": "Kita Mengoptimalkan Yang Diukur." },
  { "en": "Kapan Refleksi Paling Bermanfaat?", "id": "Secara Teratur Dan Jujur." },
  { "en": "Apa Risiko Terbesar Identitas?", "id": "Mencegah Anda Berkembang." },
  { "en": "Pegang Erat Identitas Anda?", "id": "Secara Longgar." },
  { "en": "Kebiasaan Adalah Otomatisasi Dari?", "id": "Solusi Masalah Berulang." },
  { "en": "Fase Masalah Terdiri Dari?", "id": "Petunjuk Dan Keinginan." },
  { "en": "Fase Solusi Terdiri Dari?", "id": "Respon Dan Ganjaran." },
  { "en": "Apa Yang Memicu Keinginan?", "id": "Interpretasi Petunjuk." },
  { "en": "Keinginan Adalah Perasaan Apa?", "id": "Sesuatu Yang Kurang." },
  { "en": "Respon Bergantung Pada Apa?", "id": "Kemampuan Dan Motivasi." },
  { "en": "Tujuan Utama Ganjaran Adalah?", "id": "Memuaskan Keinginan Anda." },
  { "en": "Ganjaran Mengajarkan Kita Apa?", "id": "Tindakan Mana Yang Berguna." },
  { "en": "Bagaimana Mengkategorikan Kebiasaan Anda?", "id": "Efektif Atau Tidak." },
  { "en": "Apa Itu Desain Pilihan?", "id": "Mempengaruhi Keputusan Orang." },
  { "en": "Kebiasaan Dibentuk Oleh Frekuensi?", "id": "Bukan Oleh Waktu." },
  { "en": "Apa Itu Momen Kritis?", "id": "Titik Balik Kecil." },
  { "en": "Apa Efek Lingkungan Baru?", "id": "Memicu Perilaku Baru." },
  { "en": "Setiap Lokasi Terhubung Dengan?", "id": "Satu Kebiasaan Tertentu." },
  { "en": "Bagaimana Cara Mengurangi Godaan?", "id": "Menghindarinya Sama Sekali." },
  { "en": "Orang Disiplin Adalah Orang?", "id": "Terbaik Mengatur Lingkungan." },
  { "en": "Perilaku Sangat Bergantung Pada?", "id": "Hal-Hal Yang Dilihat." },
  { "en": "Apa Yang Mendorong Perilaku Kita?", "id": "Prediksi Yang Kita Buat." },
  { "en": "Di Mana Dopamin Meningkat?", "id": "Saat Mengantisipasi Hadiah." },
  { "en": "Keinginan Adalah Mesin Dari?", "id": "Setiap Tindakan Manusia." },
  { "en": "Budaya Mengatur Perilaku Yang?", "id": "Dianggap Dapat Diterima." },
  { "en": "Kita Ingin Meniru Siapa?", "id": "Orang Sukses." },
  { "en": "Jika Perilaku Dapat Pujian?", "id": "Kita Anggap Menarik." },
  { "en": "Jika Perilaku Dapat Kritik?", "id": "Kita Anggap Tak Menarik." },
  { "en": "Bagaimana Cara Membingkai Ulang?", "id": "Ganti Kata Harus Jadi Dapat." },
  { "en": "Latihan Adalah Aksi Pembentuk?", "id": "Kecakapan Dan Keterampilan." },
  { "en": "Otak Diprogram Untuk Melakukan?", "id": "Jalan Paling Mudah." },
  { "en": "Apa Itu Energi Aktivasi?", "id": "Energi Memulai Tugas." },
  { "en": "Desain Lingkungan Yang Baik?", "id": "Mendorong Tindakan Positif." },
  { "en": "Bagaimana Membuat Kebiasaan Baik Terotomatisasi?", "id": "Keputusan Satu Kali." },
  { "en": "Apa Contoh Keputusan Satu Kali?", "id": "Beli Kasur Nyaman." },
  { "en": "Apa Tujuan Aturan Dua Menit?", "id": "Membuat Kebiasaan Mudah Dimulai." },
  { "en": "Standarisasi Datang Sebelum Apa?", "id": "Optimalisasi Tindakan." },
  { "en": "Bagaimana Cara Membentuk Kebiasaan?", "id": "Membentuknya Secara Bertahap." },
  { "en": "Otak Lebih Menyukai Hasil?", "id": "Yang Datang Segera." },
  { "en": "Apa Itu Bias Kekinian?", "id": "Menilai Hadiah Sekarang." },
  { "en": "Bagaimana Mengatasi Bias Kekinian?", "id": "Tambahkan Kepuasan Instan." },
  { "en": "Apa Itu Penguatan Positif?", "id": "Memberi Ganjaran Langsung." },
  { "en": "Mengukur Sesuatu Membuatnya Jadi?", "id": "Lebih Baik." },
  { "en": "Jangan Rusak Rantai Adalah?", "id": "Mantra Pelacakan Kebiasaan." },
  { "en": "Apa Aturan Saat Gagal?", "id": "Jangan Pernah Absen Dua Kali." },
  { "en": "Kapan Sebuah Perilaku Terasa Sakit?", "id": "Saat Ada Konsekuensi." },
  { "en": "Gen Tidak Menentukan Nasib?", "id": "Mereka Menentukan Peluang." },
  { "en": "Permainan Apa Yang Harus Dipilih?", "id": "Yang Menguntungkan Anda." },
  { "en": "Bagaimana Cara Tetap Termotivasi?", "id": "Bekerja Pada Tugas Sulit." },
  { "en": "Tanda Pertama Kebosanan Adalah?", "id": "Penurunan Kemajuan." },
  { "en": "Profesional Menunjukkan Diri Bahkan?", "id": "Saat Tidak Mood." },
  { "en": "Bagaimana Meninjau Kebiasaan Anda?", "id": "Secara Berkala." },
  { "en": "Apa Yang Membuat Kebiasaan Lengket?", "id": "Perasaan Sukses." },
  { "en": "Kebiasaan Mikro Membawa Kemenangan?", "id": "Kemenangan Kecil Cepat." },
  { "en": "Apa Itu Scorecard Keputusan?", "id": "Mengevaluasi Pilihan Anda." },
  { "en": "Identitas Fleksibel Membantu Apa?", "id": "Adaptasi Dan Pertumbuhan." },
  { "en": "Kebiasaan Adalah Jawaban Otomatis?", "id": "Atas Masalah Berulang." },
  { "en": "Mengapa Kita Butuh Kebiasaan?", "id": "Menghemat Energi Mental." },
  { "en": "Lingkaran Umpan Balik Mengontrol?", "id": "Perilaku Otomatis Kita." },
  { "en": "Bagaimana Mengubah Perilaku Secara Efektif?", "id": "Fokus Pada Identitas." },
  { "en": "Menjadi Tipe Orang Yang?", "id": "Mencapai Apa Diinginkan." },
  { "en": "Apa Itu Kesalahan Gerak?", "id": "Merencanakan Tanpa Bertindak." },
  { "en": "Apa Itu Kesalahan Tindakan?", "id": "Tindakan Yang Memberi Hasil." },
  { "en": "Belajar Tidak Menghasilkan Apa?", "id": "Hasil Tanpa Tindakan." },
  { "en": "Apa Itu Lingkungan Berdensitas Tinggi?", "id": "Penuh Dengan Petunjuk." },
  { "en": "Bagaimana Cara Memecah Kebiasaan?", "id": "Membuat Pemicunya Tak Terlihat." },
  { "en": "Apa Itu Ritual Pembukaan?", "id": "Sinyal Memulai Sesuatu." },
  { "en": "Godaan Terbesar Dalam Hidup?", "id": "Hal Yang Normal Dilakukan." },
  { "en": "Perilaku Manusia Mengikuti Hukum?", "id": "Upaya Paling Sedikit." },
  { "en": "Ciptakan Lingkungan Yang Penuh?", "id": "Dengan Pilihan Baik." },
  { "en": "Apa Itu Pembentukan Kebiasaan?", "id": "Proses Bertahap." },
  { "en": "Setiap Pilihan Punya Apa?", "id": "Pengorbanan Energi." },
  { "en": "Apa Itu Teknologi Pasif?", "id": "Membantu Tanpa Interaksi." },
  { "en": "Bagaimana Mengunci Perilaku Buruk?", "id": "Gunakan Perangkat Komitmen." },
  { "en": "Apa Itu Biaya Respon?", "id": "Usaha Untuk Bertindak." },
  { "en": "Apa Yang Membuat Perilaku Berulang?", "id": "Rasa Puas Setelahnya." },
  { "en": "Apa Yang Paling Penting?", "id": "Perasaan Setelah Kebiasaan." },
  { "en": "Penguatan Membuat Otak Mengingat?", "id": "Sesuatu Yang Baik." },
  { "en": "Kapan Pelacakan Manual Bermanfaat?", "id": "Saat Memulai Kebiasaan." },
  { "en": "Pelacakan Bisa Menjadi Penghalang?", "id": "Jika Terlalu Rumit." },
  { "en": "Bagaimana Menghukum Perilaku Buruk?", "id": "Membuatnya Sakit Seketika." },
  { "en": "Kepribadian Mempengaruhi Preferensi Apa?", "id": "Tugas Dan Aktivitas." },
  { "en": "Bagaimana Menemukan Peluang Terbaik?", "id": "Eksplorasi Dan Eksploitasi." },
  { "en": "Apa Kunci Untuk Penguasaan?", "id": "Bekerja Pada Kesulitan Optimal." },
  { "en": "Jika Sesuatu Terlalu Sulit?", "id": "Anda Akan Menyerah." },
  { "en": "Jika Sesuatu Terlalu Mudah?", "id": "Anda Akan Bosan." },
  { "en": "Kemajuan Membutuhkan Apa?", "id": "Sedikit Variasi." },
  { "en": "Sistem Refleksi Dan Tinjauan?", "id": "Mencegah Penyimpangan Jangka Panjang." },
  { "en": "Kebiasaan Meningkatkan Kebebasan Atau Menguranginya?", "id": "Meningkatkan Kebebasan." },
  { "en": "Orang Tanpa Kebiasaan Baik?", "id": "Seringkali Kurang Bebas." },
  { "en": "Apa Itu Penumpukan Godaan?", "id": "Menggabungkan Ingin Dan Butuh." },
  { "en": "Apa Itu Keinginan Tingkat Permukaan?", "id": "Keinginan Yang Jelas." },
  { "en": "Apa Itu Motif Tingkat Dalam?", "id": "Alasan Mendasar Keinginan." },
  { "en": "Contoh Motif Tingkat Dalam?", "id": "Diterima, Terhubung, Aman." },
  { "en": "Bagaimana Otak Melihat Dunia?", "id": "Dalam Sudut Pandang Diri." },
  { "en": "Pikiran Negatif Bisa Merusak?", "id": "Kebiasaan Baik Anda." },
  { "en": "Buat Ritual Sebelum Tugas Sulit?", "id": "Meningkatkan Peluang Sukses." },
  { "en": "Apa Itu Otomatisitas?", "id": "Kemampuan Tanpa Berpikir." },
  { "en": "Seberapa Cepat Kebiasaan Terbentuk?", "id": "Bervariasi Untuk Setiap Orang." },
  { "en": "Tindakan Paling Efektif Adalah?", "id": "Yang Paling Mudah Dilakukan." },
  { "en": "Apa Itu Reset Ruangan?", "id": "Mengembalikan Ruang Ke Awal." },
  { "en": "Bagaimana Membuat Kebiasaan Baik Terasa Enak?", "id": "Gunakan Penguatan." },
  { "en": "Apa Itu Loyalitas Token?", "id": "Memberi Hadiah Kecil." },
  { "en": "Apa Itu Efek Hawthorne?", "id": "Perubahan Karena Diobservasi." },
  { "en": "Pelacakan Otomatis Membutuhkan Apa?", "id": "Perangkat Atau Aplikasi." },
  { "en": "Kontrak Kebiasaan Harus Ditulis?", "id": "Secara Jelas Dan Rinci." },
  { "en": "Gen Membimbing Kita Ke Arah?", "id": "Peluang Yang Sesuai." },
  { "en": "Bagaimana Kebosanan Menjadi Produktif?", "id": "Mendorong Kreativitas." },
  { "en": "Kapan Harus Berhenti Dari Sesuatu?", "id": "Saat Peluang Lebih Baik." },
  { "en": "Penguasaan Adalah Praktik Yang?", "id": "Tidak Pernah Berakhir." },
  { "en": "Kebiasaan Adalah Fondasi Dari?", "id": "Sistem Kehidupan Anda." },
  { "en": "Setiap Suara Membangun Cerita?", "id": "Tentang Diri Anda." },
  { "en": "Apa Itu Efek Diderot?", "id": "Satu Pembelian Memicu Lainnya." },
  { "en": "Bagaimana Kita Melihat Dunia?", "id": "Bukan Apa Adanya." },
  { "en": "Lingkungan Adalah Tangan Tak Terlihat?", "id": "Yang Membentuk Perilaku." },
  { "en": "Bagaimana Konteks Mempengaruhi Keputusan?", "id": "Secara Halus Tapi Kuat." },
  { "en": "Disiplin Diri Berlebihan Cenderung?", "id": "Gagal Dalam Jangka Panjang." },
  { "en": "Apa Itu Otak Kadal?", "id": "Bagian Otak Primitif." },
  { "en": "Otak Modern Mencari Apa?", "id": "Kesenangan Dan Kemudahan." },
  { "en": "Bagaimana Cara Membuat Kebiasaan Buruk Mustahil?", "id": "Gunakan Perangkat Komitmen." },
  { "en": "Apa Itu Jarak Antara Tindakan?", "id": "Jumlah Langkah Yang Diperlukan." },
  { "en": "Mengapa Kebiasaan Awal Penting?", "id": "Menentukan Jalan Anda." },
  { "en": "Kebiasaan Gerbang Mengarah Ke?", "id": "Kebiasaan Produktif Lainnya." },
  { "en": "Ketidakcocokan Antara Hadiah Segera?", "id": "Dan Hadiah Tertunda." },
  { "en": "Manusia Berevolusi Dalam Lingkungan?", "id": "Kepuasan Segera." },
  { "en": "Apa Itu Visualisasi Kemajuan?", "id": "Melihat Seberapa Jauh Anda." },
  { "en": "Bagaimana Agar Tidak Menyerah?", "id": "Jangan Melewatkan Dua Kali." },
  { "en": "Siapa Yang Paling Mungkin Berhasil?", "id": "Mereka Yang Punya Rencana." },
  { "en": "Rasa Sakit Adalah Guru?", "id": "Yang Efektif." },
  { "en": "Bagaimana Gen Mempengaruhi Kebiasaan?", "id": "Membuatnya Lebih Mudah." },
  { "en": "Jangan Hanya Bekerja Keras?", "id": "Bekerja Pada Hal Tepat." },
  { "en": "Bagaimana Menemukan Kebiasaan Tepat?", "id": "Coba Banyak Hal." },
  { "en": "Apa Yang Terasa Seperti Kesenangan?", "id": "Adalah Pekerjaan Tepat." },
  { "en": "Keterlibatan Terjadi Pada Batas?", "id": "Kemampuan Anda Saat Ini." },
  { "en": "Bagaimana Kebosanan Membantu Anda?", "id": "Mendorong Anda Maju." },
  { "en": "Para Ahli Merasa Bosan?", "id": "Sama Seperti Orang Lain." },
  { "en": "Perbedaan Ahli Dan Amatir?", "id": "Ahli Tetap Melakukannya." },
  { "en": "Apa Itu Paradoks Pilihan?", "id": "Terlalu Banyak Pilihan Sulit." },
  { "en": "Identitas Harus Menjadi Bintang Utara?", "id": "Bukan Kandang Yang Membatasi." },
  { "en": "Setiap Keyakinan Diperoleh Melalui?", "id": "Pengalaman Dan Bukti." },
  { "en": "Kebiasaan Kecil Membuat Perbedaan?", "id": "Seiring Berjalannya Waktu." },
  { "en": "Apa Itu Lembah Kekecewaan?", "id": "Saat Hasil Tak Terlihat." },
  { "en": "Kemajuan Sejati Tidak Pernah?", "id": "Berupa Garis Lurus." },
  { "en": "Tujuan Terikat Pada Hasil?", "id": "Sistem Terikat Proses." },
  { "en": "Apa Yang Membuat Perbedaan Nyata?", "id": "Komitmen Pada Proses." },
  { "en": "Perubahan Perilaku Adalah Perubahan?", "id": "Perubahan Identitas Sejati." },
  { "en": "Proses Dua Langkah Sederhana?", "id": "Putuskan, Lalu Buktikan." },
  { "en": "Apa Fungsi Otak Kita?", "id": "Mengotomatiskan Solusi." },
  { "en": "Apa Yang Kita Cermati?", "id": "Mempengaruhi Pilihan Kita." },
  { "en": "Waktu Dan Lokasi Adalah?", "id": "Pemicu Perilaku Paling Kuat." },
  { "en": "Rencana Spesifik Meningkatkan Apa?", "id": "Kemungkinan Anda Bertindak." },
  { "en": "Desain Ulang Hidup Anda?", "id": "Agar Pilihan Baik Jelas." },
  { "en": "Konteks Adalah Petunjuk Untuk?", "id": "Perilaku Yang Sesuai." },
  { "en": "Dopamin Bukan Hanya Tentang Kesenangan?", "id": "Juga Tentang Ekspektasi." },
  { "en": "Harapan Akan Pengalaman Menyenangkan?", "id": "Memotivasi Kita Bertindak." },
  { "en": "Gabungkan Kebiasaan Sulit Dengan?", "id": "Sesuatu Yang Anda Nikmati." },
  { "en": "Perilaku Kita Cenderung Mengikuti?", "id": "Norma Kelompok." },
  { "en": "Apa Yang Diinginkan Suku?", "id": "Sering Kali Kita Inginkan." },
  { "en": "Manfaatkan Kekuatan Norma Sosial?", "id": "Untuk Kebiasaan Baik." },
  { "en": "Apa Motivasi Mendasar Kita?", "id": "Menghindari Rasa Sakit." },
  { "en": "Setiap Tindakan Membutuhkan Jumlah?", "id": "Energi Tertentu." },
  { "en": "Semakin Banyak Langkah, Semakin?", "id": "Sulit Suatu Tindakan." },
  { "en": "Kurangi Jumlah Langkah Antara?", "id": "Anda Dan Kebiasaan Baik." },
  { "en": "Tingkatkan Jumlah Langkah Antara?", "id": "Anda Dan Kebiasaan Buruk." },
  { "en": "Kebiasaan Adalah Keputusan Otomatis?", "id": "Yang Menghemat Energi." },
  { "en": "Bagaimana Menguasai Momen Menentukan?", "id": "Optimalkan Pilihan Kecil." },
  { "en": "Kebiasaan Sederhana Seringkali Adalah?", "id": "Gerbang Menuju Perilaku Besar." },
  { "en": "Apa Itu Ritual Penutupan?", "id": "Sinyal Pekerjaan Selesai." },
  { "en": "Apa Itu Aturan Kardinal?", "id": "Jadikan Segera Memuaskan." },
  { "en": "Bagaimana Perasaan Sukses Membantu?", "id": "Mendorong Pengulangan." },
  { "en": "Apa Itu Ganjaran Intrinsik?", "id": "Kepuasan Dari Tindakan." },
  { "en": "Ganjaran Ekstrinsik Datang Dari?", "id": "Sumber Luar." },
  { "en": "Pelacak Visual Terlihat Jelas?", "id": "Sebagai Pengingat Tindakan." },
  { "en": "Bagaimana Kontrak Mengikat Anda?", "id": "Pada Janji." },
  { "en": "Apa Itu Taruhan Komitmen?", "id": "Menambahkan Biaya Kegagalan." },
  { "en": "Gen Mempengaruhi Respon Terhadap?", "id": "Lingkungan Sekitar Anda." },
  { "en": "Jangan Pilih Kebiasaan Populer?", "id": "Pilih Yang Sesuai." },
  { "en": "Apa Itu Efek Pemenang Beruntun?", "id": "Momentum Positif." },
  { "en": "Bagaimana Variabilitas Membuat Kecanduan?", "id": "Ganjaran Yang Tak Terduga." },
  { "en": "Orang Hebat Tidak Punya?", "id": "Motivasi Lebih Besar." },
  { "en": "Mereka Hanya Lebih Baik?", "id": "Dalam Menghadapi Kebosanan." },
  { "en": "Tanpa Refleksi Kita Bisa?", "id": "Menemukan Alasan Rasional." },
  { "en": "Apa Itu Kesalahan Pembenaran Diri?", "id": "Membenarkan Tindakan Buruk." },
  { "en": "Rahasia Hasil Abadi Adalah?", "id": "Perbaikan Tanpa Akhir." },
  { "en": "Setiap Kebiasaan Adalah Bagian Dari?", "id": "Sistem Yang Lebih Besar." },
  { "en": "Apa Itu Langkah Mundur Terprogram?", "id": "Kemunduran Yang Disengaja." },
  { "en": "Mengapa Kita Melebih-lebihkan Peristiwa Besar?", "id": "Karena Dampaknya Terlihat." },
  { "en": "Mengapa Kita Meremehkan Perbaikan Kecil?", "id": "Dampaknya Tidak Terlihat." },
  { "en": "Bagaimana Bambu Tumbuh?", "id": "Tidak Terlihat Lalu Cepat." },
  { "en": "Kesabaran Adalah Kunci Dalam?", "id": "Membangun Kebiasaan." },
  { "en": "Apa Tiga 'P' Perubahan?", "id": "Proses, Kesabaran, Ketekunan (Perseverance)." },
  { "en": "Tujuan Membuat Anda Bahagia?", "id": "Hanya Untuk Sesaat." },
  { "en": "Apa Itu Yo-Yo Effect?", "id": "Kembali Ke Kebiasaan Lama." },
  { "en": "Perilaku Selaras Dengan Identitas?", "id": "Cenderung Jadi Kebiasaan." },
  { "en": "Perilaku Bertentangan Dengan Identitas?", "id": "Tidak Akan Bertahan Lama." },
  { "en": "Petunjuk Bisa Sangat Halus?", "id": "Hingga Kita Tak Sadar." },
  { "en": "Apa Itu Hasrat?", "id": "Dorongan Untuk Mengubah Keadaan." },
  { "en": "Semua Keinginan Adalah Tentang?", "id": "Mengubah Perasaan Anda." },
  { "en": "Apa Itu Penumpukan Lokasi?", "id": "Satu Tempat Satu Guna." },
  { "en": "Mengapa Bergaul Dengan Orang Sukses?", "id": "Menarik Anda Ke Atas." },
  { "en": "Bagaimana Mengubah Kebiasaan Sulit?", "id": "Ubah Cara Pandang Anda." },
  { "en": "Bagaimana Belajar Lebih Cepat?", "id": "Fokus Pada Pengulangan." },
  { "en": "Apa Itu Titik Keputusan Kritis?", "id": "Pilihan Dua Menit Pertama." },
  { "en": "Tindakan Yang Paling Dihargai?", "id": "Adalah Yang Diulang." },
  { "en": "Manfaatkan Sifat Malas Manusia?", "id": "Untuk Kebaikan Anda." },
  { "en": "Jembatan Antara Keinginan Dan Tindakan?", "id": "Adalah Kemudahan." },
  { "en": "Apa Hadiah Terbaik?", "id": "Kemajuan Itu Sendiri." },
  { "en": "Bagaimana Menjaga Momentum?", "id": "Tetap Di Bawah Ambang Batas." },
  { "en": "Apa Itu Efek Zeigarnik?", "id": "Mengingat Tugas Tak Selesai." },
  { "en": "Bagaimana Mengakhiri Penundaan?", "id": "Jadikan Langkah Berikutnya Jelas." },
  { "en": "Kapan Harus Mempercayai Gen Anda?", "id": "Saat Memilih Arah." },
  { "en": "Kapan Harus Mengabaikan Gen Anda?", "id": "Saat Bekerja Keras." },
  { "en": "Apa Peran Kebosanan Dalam Sukses?", "id": "Ujian Sebenarnya Ketekunan." },
  { "en": "Apa Yang Menjaga Anda Tetap Sadar?", "id": "Sistem Refleksi." },
  { "en": "Identitas Sejati Anda Adalah?", "id": "Identitas Kebiasaan Anda." },
  { "en": "Hasil Kecil Tidak Terlihat?", "id": "Sampai Titik Kritis." },
  { "en": "Terobosan Adalah Produk Dari?", "id": "Kebiasaan Sehari-Hari." },
  { "en": "Apa Perbedaan Antara Tujuan?", "id": "Dan Sistem Anda." },
  { "en": "Tujuan Bagus Untuk Merencanakan?", "id": "Kemajuan Anda." },
  { "en": "Sistem Bagus Untuk Benar-Benar?", "id": "Membuat Kemajuan." },
  { "en": "Identitas Berarti Secara Harfiah?", "id": "Keberadaan Yang Berulang." },
  { "en": "Kebanggaan Pada Identitas Mencegah?", "id": "Anda Dari Peningkatan." },
  { "en": "Bagaimana Cara Mengatasi Papan Skor?", "id": "Fokus Pada Tindakan Sadar." },
  { "en": "Mengapa Kesadaran Selalu Mendahului?", "id": "Perubahan Yang Diinginkan." },
  { "en": "Apa Yang Diinginkan Otak?", "id": "Ganjaran Yang Terprediksi." },
  { "en": "Lingkungan Anda Adalah Petunjuk?", "id": "Yang Paling Kuat." },
  { "en": "Mengapa Kita Mengikuti Norma?", "id": "Agar Sesuai Dan Diterima." },
  { "en": "Cara Tercepat Mengubah Diri?", "id": "Ubah Lingkaran Sosial." },
  { "en": "Tindakan Yang Paling Alamiah?", "id": "Membutuhkan Energi Terkecil." },
  { "en": "Apa Itu Lingkungan Gesekan Rendah?", "id": "Mudah Melakukan Hal Benar." },
  { "en": "Apa Itu Lingkungan Gesekan Tinggi?", "id": "Sulit Melakukan Hal Salah." },
  { "en": "Setiap Kebiasaan Bermula Dari?", "id": "Keputusan Kecil." },
  { "en": "Tindakan Awal Membuka Jalan?", "id": "Untuk Tindakan Berikutnya." },
  { "en": "Apa Yang Mengakhiri Lingkaran Kebiasaan?", "id": "Ganjaran Yang Memuaskan." },
  { "en": "Pelacakan Kebiasaan Itu Sendiri?", "id": "Adalah Sebuah Ganjaran." },
  { "en": "Melihat Kemajuan Adalah Bentuk?", "id": "Umpan Balik Positif." },
  { "en": "Kesalahan Tidak Merusak Anda?", "id": "Jika Anda Belajar Darinya." },
  { "en": "Apa Itu Mitra Tanggung Jawab?", "id": "Seseorang Yang Peduli." },
  { "en": "Gen Tidak Menghilangkan Kebutuhan?", "id": "Kerja Keras." },
  { "en": "Apa Itu Aturan Goldilocks?", "id": "Tantangan Tingkat Optimal." },
  { "en": "Kemajuan Hanya Terjadi Jika?", "id": "Tugasnya Cukup Menantang." },
  { "en": "Kemenangan Kecil Memberi Bahan Bakar?", "id": "Motivasi Jangka Panjang." },
  { "en": "Bagaimana Menjaga Kebiasaan Tetap Segar?", "id": "Perkenalkan Variasi Kecil." },
  { "en": "Apa Itu Peninjauan Identitas?", "id": "Mengevaluasi Keyakinan Anda." },
  { "en": "Bagaimana Agar Tidak Tergelincir?", "id": "Miliki Rencana Pemulihan." },
  { "en": "Kebiasaan Atom Adalah Bagian?", "id": "Sistem Yang Lebih Besar." },
  { "en": "Perbaikan Satu Persen Tidak?", "id": "Terlihat Pada Awalnya." },
  { "en": "Apa Yang Menghasilkan Kemajuan Nyata?", "id": "Akumulasi Kemenangan Kecil." },
  { "en": "Kebahagiaan Adalah Produk Sampingan?", "id": "Sistem Yang Baik." },
  { "en": "Jangan Mengejar Kebahagiaan Secara Langsung?", "id": "Bangun Sistem Untuknya." },
  { "en": "Apa Yang Membentuk Diri Anda?", "id": "Bukti-Bukti Kecil." },
  { "en": "Kebiasaan Adalah Fondasi Dari?", "id": "Keyakinan Identitas." },
  { "en": "Fase Pertama Perubahan Perilaku?", "id": "Menyadari Petunjuknya." },
  { "en": "Strategi Penumpukan Kebiasaan Memanfaatkan?", "id": "Momentum Perilaku." },
  { "en": "Bagaimana Menjadikan Petunjuk Lebih Jelas?", "id": "Desain Ulang Lingkungan." },
  { "en": "Bagaimana Keinginan Bekerja?", "id": "Menginginkan Perubahan Keadaan." },
  { "en": "Apa Itu Lingkaran Umpan Balik Dopamin?", "id": "Antisipasi, Tindakan, Ganjaran." },
  { "en": "Kita Cenderung Mengadopsi Kebiasaan?", "id": "Yang Dianggap Normal." },
  { "en": "Bagaimana Membingkai Ulang Kebiasaan Sulit?", "id": "Fokus Pada Manfaatnya." },
  { "en": "Apa Itu Keadaan Aliran?", "id": "Fokus Penuh." },
  { "en": "Bagaimana Mencapai Keadaan Aliran?", "id": "Tantangan Sulit Optimal." },
  { "en": "Apa Itu Desain Untuk Kemalasan?", "id": "Membuat Pilihan Baik Mudah." },
  { "en": "Apa Itu Opsi Bawaan?", "id": "Pilihan Yang Telah Ditetapkan." },
  { "en": "Manfaatkan Opsi Bawaan Untuk?", "id": "Mendorong Kebiasaan Baik." },
  { "en": "Tujuan Aturan Dua Menit?", "id": "Hanya Untuk Memulai." },
  { "en": "Bagaimana Cara Mengotomatiskan Keputusan?", "id": "Gunakan Daftar Periksa." },
  { "en": "Apa Itu Efek Akhir Puncak?", "id": "Mengingat Puncak Dan Akhir." },
  { "en": "Bagaimana Mengakhiri Kebiasaan Dengan Baik?", "id": "Dengan Perasaan Sukses." },
  { "en": "Pelacakan Kebiasaan Adalah Bentuk?", "id": "Pengukuran Objektif." },
  { "en": "Bagaimana Mengukur Kebiasaan Kualitatif?", "id": "Gunakan Skala Sederhana." },
  { "en": "Jangan Menjadi Budak Angka?", "id": "Gunakan Untuk Panduan." },
  { "en": "Apa Itu Pemulihan Cepat?", "id": "Kunci Jangka Panjang Sukses." },
  { "en": "Biaya Kebiasaan Baik Anda?", "id": "Ada Di Masa Sekarang." },
  { "en": "Biaya Kebiasaan Buruk Anda?", "id": "Ada Di Masa Depan." },
  { "en": "Pilih Pertarungan Yang Tepat?", "id": "Sesuai Dengan Kekuatan Anda." },
  { "en": "Bagaimana Mempertahankan Motivasi Tetap Tinggi?", "id": "Rasakan Kemajuan Terus-Menerus." },
  { "en": "Apa Itu Titik Manis Kesulitan?", "id": "Di Tepi Kemampuan." },
  { "en": "Setiap Latihan Harus Memiliki?", "id": "Sedikit Tingkat Kesulitan." },
  { "en": "Apa Itu Penguasaan Disengaja?", "id": "Latihan Dengan Tujuan." },
  { "en": "Bagaimana Sistem Mempertahankan Anda?", "id": "Saat Motivasi Menurun." },
  { "en": "Identitas Anda Tidak Tetap?", "id": "Itu Bisa Berubah." },
  { "en": "Apa Itu Bias Konfirmasi?", "id": "Mencari Bukti Keyakinan." },
  { "en": "Tantang Keyakinan Anda Secara?", "id": "Teratur Dan Sengaja." },
  { "en": "Apa Itu Aturan Lima Menit?", "id": "Lakukan Selama Lima Menit." },
  { "en": "Bagaimana Mengatasi Perasaan Malas?", "id": "Mulailah Dengan Sangat Kecil." },
  { "en": "Apa Itu Efek Domino?", "id": "Satu Kebiasaan Memicu Lainnya." },
  { "en": "Bagaimana Memanfaatkan Efek Domino?", "id": "Mulai Dengan Kebiasaan Kunci." },
  { "en": "Apa Itu Kebiasaan Kunci?", "id": "Memicu Perubahan Luas." },
  { "en": "Tujuan Bukan Satu-Satunya Arah?", "id": "Nilai Juga Memberi Arah." },
  { "en": "Apa Beda Tujuan Dan Nilai?", "id": "Tujuan Dicapai, Nilai Dijalani." },
  { "en": "Identitas Anda Adalah Cerminan?", "id": "Nilai-Nilai Anda." },
  { "en": "Bagaimana Mengenali Petunjuk Tersembunyi?", "id": "Latih Kesadaran Diri." },
  { "en": "Apa Itu Kelelahan Keputusan?", "id": "Kualitas Keputusan Menurun." },
  { "en": "Bagaimana Mengurangi Kelelahan Keputusan?", "id": "Otomatiskan Keputusan Rutin." },
  { "en": "Mengapa Lingkungan Mengalahkan Tekad?", "id": "Karena Petunjuknya Konstan." },
  { "en": "Bagaimana Keinginan Berbeda Antar Individu?", "id": "Berdasarkan Preferensi Pribadi." },
  { "en": "Apa Peran Imajinasi Dalam Keinginan?", "id": "Membayangkan Ganjaran." },
  { "en": "Perilaku Menular Adalah Hasil?", "id": "Pengaruh Sosial." },
  { "en": "Bagaimana Mengatasi Pengaruh Sosial Negatif?", "id": "Batasi Paparan." },
  { "en": "Pikiran Anda Menciptakan Perasaan?", "id": "Yang Mendorong Tindakan." },
  { "en": "Kunci Perubahan Adalah Kesadaran?", "id": "Bukan Kritik Diri." },
  { "en": "Apa Itu Desain Inklusif?", "id": "Membuatnya Mudah Untuk Semua." },
  { "en": "Bagaimana Meminimalkan Usaha Mental?", "id": "Sederhanakan Tugas." },
  { "en": "Apa Itu Keputusan Satu Kali?", "id": "Pilihan Dengan Hasil Berulang." },
  { "en": "Ganjaran Harus Menguatkan Apa?", "id": "Identitas Yang Diinginkan." },
  { "en": "Apa Itu Hadiah Variabel?", "id": "Ganjaran Yang Tak Terduga." },
  { "en": "Hadiah Variabel Sangat Efektif?", "id": "Dalam Membentuk Kebiasaan." },
  { "en": "Bagaimana Mengukur Tanpa Menghakimi?", "id": "Fokus Pada Data." },
  { "en": "Jangan Biarkan Pengukuran Merusak?", "id": "Tujuan Awal Anda." },
  { "en": "Kapan Harus Mengabaikan Pelacakan?", "id": "Jika Menjadi Obsesi." },
  { "en": "Apa Itu Aturan 'Jangan Kosongkan'?", "id": "Isi Kembali Setelah Digunakan." },
  { "en": "Bagaimana Gen Mempengaruhi Motivasi?", "id": "Membuat Sesuatu Terasa Mudah." },
  { "en": "Eksplorasi Adalah Tentang Menemukan?", "id": "Kecocokan Terbaik Anda." },
  { "en": "Eksploitasi Adalah Tentang Memaksimalkan?", "id": "Potensi Yang Ditemukan." },
  { "en": "Kebosanan Adalah Harga Dari?", "id": "Penguasaan Suatu Bidang." },
  { "en": "Bagaimana Menghindari Stagnasi?", "id": "Terus Tingkatkan Tantangan." },
  { "en": "Apa Peran Refleksi Diri?", "id": "Mengevaluasi Dan Menyesuaikan." },
  { "en": "Identitas Anda Bukan Batu?", "id": "Itu Bisa Dibentuk." },
  { "en": "Apa Itu Efek Dataran Tinggi?", "id": "Kemajuan Yang Melambat." },
  { "en": "Bagaimana Melewati Dataran Tinggi?", "id": "Perkenalkan Tantangan Baru." },
  { "en": "Hasil Adalah Buah Dari?", "id": "Proses Yang Konsisten." },
  { "en": "Fokus Pada Siapa Anda Ingin?", "id": "Menjadi Setiap Hari." },
  { "en": "Setiap Pilihan Kecil Memperkuat?", "id": "Identitas Yang Diinginkan." },
  { "en": "Bagaimana Membuat Kebiasaan Tetap Ada?", "id": "Ikat Dengan Identitas." },
  { "en": "Apa Itu 'Pemicu Tindakan'?", "id": "Niat Implementasi Spesifik." },
  { "en": "Bagaimana Menggunakan 'Penumpukan Temptasi'?", "id": "Lakukan Dulu Yang Sulit." },
  { "en": "Kekuatan Terbesar Dari Suku?", "id": "Menormalkan Perilaku." },
  { "en": "Pilih Suku Yang Punya?", "id": "Kebiasaan Yang Anda Inginkan." },
  { "en": "Cara Pandang Anda Mempengaruhi?", "id": "Perasaan Dan Tindakan." },
  { "en": "Latihan Membuat Saraf Menjadi?", "id": "Lebih Efisien." },
  { "en": "Apa Itu 'Desain Berpusat Manusia'?", "id": "Fokus Pada Kemudahan Pengguna." },
  { "en": "Momen Setelah Menyelesaikan Tugas?", "id": "Adalah Saat Paling Memuaskan." },
  { "en": "Bagaimana 'Aturan Seinfeld' Bekerja?", "id": "Jangan Pernah Putus Rantai." },
  { "en": "Apa Risiko Terbesar Gagal?", "id": "Berhenti Mencoba Sama Sekali." },
  { "en": "Bagaimana Membuat Konsekuensi Negatif Jelas?", "id": "Gunakan Kontrak Kebiasaan." },
  { "en": "Gen Memuat Peta Peluang?", "id": "Bukan Peta Takdir." },
  { "en": "Apa Itu 'Prinsip Komitmen'?", "id": "Konsisten Dengan Pilihan Lalu." },
  { "en": "Kapan Waktu Terbaik Untuk Berefleksi?", "id": "Saat Tenang Dan Sendiri." },
  { "en": "Identitas Anda Adalah Sistem Kepercayaan?", "id": "Tentang Diri Anda." },
  { "en": "Bagaimana Mengubah Sistem Kepercayaan?", "id": "Ubah Kebiasaan Anda." },
  { "en": "Tujuan Baik Untuk Memenangkan Permainan?", "id": "Sistem Untuk Terus Bermain." },
  { "en": "Apa Itu 'Hukum Gall'?", "id": "Sistem Kompleks Berhasil Berevolusi." },
  { "en": "Mulai Dengan Sistem Sederhana?", "id": "Lalu Kembangkan Seiring Waktu." },
  { "en": "Apa Itu Petunjuk Paling Kuat?", "id": "Yang Terintegrasi Dalam Rutinitas." },
  { "en": "Dua Petunjuk Paling Umum?", "id": "Waktu Dan Lokasi." },
  { "en": "Apa Itu 'Spiral Positif'?", "id": "Satu Kebiasaan Baik Memicu Lainnya." },
  { "en": "Manusia Ingin Meniru Tiga Kelompok?", "id": "Dekat, Banyak, Berkuasa." },
  { "en": "Jika Anda Tidak Bisa Menang?", "id": "Ubah Aturan Mainnya." },
  { "en": "Apa Itu 'Titik Pemicu'?", "id": "Momen Sebelum Kebiasaan Dimulai." },
  { "en": "Bagaimana Mengurangi Usaha?", "id": "Siapkan Segalanya Sebelumnya." },
  { "en": "Apa Peran Ganjaran Tak Terduga?", "id": "Menjaga Minat Tetap Tinggi." },
  { "en": "Pelacakan Kebiasaan Adalah Bukti?", "id": "Komitmen Pada Diri." },
  { "en": "Bagaimana Jika Anda Lupa Melacak?", "id": "Jangan Khawatir, Lanjutkan." },
  { "en": "Apa Itu 'Efek Umpan'?", "id": "Pilihan Ketiga Mengubah Preferensi." },
  { "en": "Bagaimana Menggunakan Efek Umpan?", "id": "Buat Pilihan Baik Menonjol." },
  { "en": "Jangan Biarkan Satu Pengukuran?", "id": "Mendefinisikan Diri Anda." },
  { "en": "Bekerja Keras Pada Hal Salah?", "id": "Tidak Akan Membawa Hasil." },
  { "en": "Kepuasan Adalah Musuh Dari?", "id": "Peningkatan Lebih Lanjut." },
  { "en": "Bagaimana Tetap Lapar Kemajuan?", "id": "Tetapkan Tujuan Lebih Tinggi." },
  { "en": "Apa Itu 'Kutukan Pengetahuan'?", "id": "Sulit Mengingat Saat Pemula." },
  { "en": "Ajarkan Orang Lain Untuk?", "id": "Memperkuat Pemahaman Anda." },
  { "en": "Apa Itu 'Efek Pygmalion'?", "id": "Harapan Tinggi Memicu Kinerja." },
  { "en": "Harapan Orang Lain Mempengaruhi?", "id": "Perilaku Dan Hasil Anda." },
  { "en": "Apa Itu 'Bias Aksi'?", "id": "Kecenderungan Bertindak Tanpa Berpikir." },
  { "en": "Kapan Waktu Terbaik Untuk Diam?", "id": "Saat Emosi Sedang Tinggi." },
  { "en": "Apa Itu 'Prinsip Pareto'?", "id": "Delapan Puluh Persen Hasil." },
  { "en": "Identifikasi Kebiasaan Paling Penting?", "id": "Yang Memberi Hasil Terbesar." },
  { "en": "Apa Itu 'Lingkaran Kompetensi'?", "id": "Area Dimana Anda Ahli." },
  { "en": "Bermainlah Di Dalam Lingkaran?", "id": "Kompetensi Anda." },
  { "en": "Bagaimana Memperluas Lingkaran Kompetensi?", "id": "Belajar Dan Berlatih." },
  { "en": "Apa Itu 'Aturan Sepuluh Ribu Jam'?", "id": "Kunci Menjadi Ahli." },
  { "en": "Kuantitas Mendahului Kualitas?", "id": "Saat Memulai Sesuatu." },
  { "en": "Lakukan Banyak Pengulangan Dulu?", "id": "Baru Fokus Pada Kualitas." },
  { "en": "Apa Itu 'Efek Fresh Start'?", "id": "Lebih Mudah Memulai Baru." },
  { "en": "Manfaatkan Momen Awal Baru?", "id": "Untuk Membangun Kebiasaan." },
  { "en": "Apa Itu 'Bias Proyeksi'?", "id": "Asumsi Orang Lain Berpikir Sama." },
  { "en": "Cobalah Untuk Memahami Perspektif?", "id": "Orang Lain." },
  { "en": "Apa Itu 'Hukum Parkinson'?", "id": "Pekerjaan Mengisi Waktu Tersedia." },
  { "en": "Tetapkan Batas Waktu Ketat?", "id": "Untuk Meningkatkan Efisiensi." },
  { "en": "Apa Itu 'Efek IKEA'?", "id": "Lebih Menghargai Buatan Sendiri." },
  { "en": "Libatkan Diri Dalam Proses?", "id": "Untuk Meningkatkan Komitmen." },
  { "en": "Apa Itu 'Bias Kelangsungan Hidup'?", "id": "Fokus Pada Yang Berhasil." },
  { "en": "Pelajari Juga Kegagalan Orang?", "id": "Bukan Hanya Kesuksesan." },
  { "en": "Apa Itu 'Efek Ben Franklin'?", "id": "Orang Suka Membantu Lagi." },
  { "en": "Mintalah Bantuan Kecil Dahulu?", "id": "Untuk Membangun Hubungan." },
  { "en": "Apa Itu 'Prinsip Peter'?", "id": "Naik Hingga Tingkat Inkompetensi." },
  { "en": "Jangan Terus Mengejar Promosi?", "id": "Jika Tidak Sesuai." },
  { "en": "Apa Itu 'Hukum Goodhart'?", "id": "Ukuran Menjadi Target, Berhenti." },
  { "en": "Ukuran Haruslah Sebuah Panduan?", "id": "Bukan Tujuan Akhir." },
  { "en": "Apa Itu 'Hukum Hofstadter'?", "id": "Selalu Butuh Waktu Lebih Lama." },
  { "en": "Berikan Ruang Ekstra Dalam?", "id": "Perencanaan Waktu Anda." },
  { "en": "Apa Itu 'Efek Kurang-Dari-Satu-Persen'?", "id": "Meremehkan Probabilitas Kecil." },
  { "en": "Waspadai Risiko Kecil Tapi?", "id": "Berpotensi Bencana." },
  { "en": "Apa Itu 'Teori Prospek'?", "id": "Menghindari Kerugian Lebih Penting." },
  { "en": "Bingkai Kebiasaan Sebagai Keuntungan?", "id": "Bukan Menghindari Kerugian." },
  { "en": "Apa Itu 'Heuristik Ketersediaan'?", "id": "Menilai Berdasarkan Ingatan Mudah." },
  { "en": "Cari Informasi Yang Bertentangan?", "id": "Dengan Opini Anda." },
  { "en": "Apa Itu 'Efek Pelicano'?", "id": "Mengingat Yang Belum Selesai." },
  { "en": "Selesaikan Tugas Kecil Untuk?", "id": "Mendapatkan Momentum." },
  { "en": "Apa Itu 'Efek Kontras'?", "id": "Persepsi Dipengaruhi Perbandingan." },
  { "en": "Hindari Membandingkan Diri Dengan?", "id": "Orang Lain Secara Berlebihan." },
  { "en": "Fokus Pada Kemajuan Anda?", "id": "Bukan Posisi Orang Lain." },
  { "en": "Apa Itu 'Bias Otoritas'?", "id": "Terlalu Percaya Pada Figur Otoritas." },
  { "en": "Pikirkan Secara Kritis Selalu?", "id": "Apapun Sumbernya." },
  { "en": "Apa Itu 'Kesesatan Naratif'?", "id": "Membuat Cerita Dari Fakta." },
  { "en": "Waspadai Cerita Yang Terlalu?", "id": "Rapi Dan Sederhana." },
  { "en": "Apa Itu 'Bias Hasil'?", "id": "Menilai Keputusan Dari Hasil." },
  { "en": "Fokus Pada Proses Yang Baik?", "id": "Bukan Hanya Hasil Akhir." },
  { "en": "Apa Itu 'Efek Gerbong Kereta'?", "id": "Melakukan Sesuatu Karena Banyak." },
  { "en": "Pikirkan Sendiri, Jangan Hanya?", "id": "Mengikuti Keramaian." },
  { "en": "Apa Itu 'Kekeliruan Biaya Terbenam'?", "id": "Melanjutkan Karena Sudah Investasi." },
  { "en": "Bersedia Untuk Berhenti Dari?", "id": "Sesuatu Yang Tidak Berhasil." },
  { "en": "Apa Itu 'Bias Status Quo'?", "id": "Lebih Suka Hal Tetap Sama." },
  { "en": "Perubahan Bisa Jadi Baik?", "id": "Meskipun Terasa Tidak Nyaman." },
  { "en": "Apa Itu 'Bias Present'?", "id": "Menghargai Sekarang Daripada Nanti." },
  { "en": "Visualisasikan Manfaat Jangka Panjang?", "id": "Untuk Mengalahkan Godaan." },
  { "en": "Apa Itu 'Efek Jangkar'?", "id": "Terpaku Pada Informasi Pertama." },
  { "en": "Kumpulkan Beberapa Poin Data?", "id": "Sebelum Membuat Keputusan." },
  { "en": "Apa Itu 'Bias Titik Buta'?", "id": "Melihat Bias Pada Orang Lain." },
  { "en": "Sadarilah Bahwa Anda Juga?", "id": "Memiliki Bias Kognitif." },
  { "en": "Bagaimana Perasaan Membentuk Kebiasaan?", "id": "Perasaanlah Yang Mengajar." },
  { "en": "Ganjaran Terbaik Adalah Yang?", "id": "Membuat Anda Merasa Baik." },
  { "en": "Apa Yang Membuat Kebiasaan Buruk Menarik?", "id": "Hasil Instan Yang Menyenangkan." },
  { "en": "Bagaimana Cara Mengalahkan Kebiasaan Buruk?", "id": "Jadikan Hasilnya Tidak Memuaskan." },
  { "en": "Apa Itu 'Pembersihan Lingkungan'?", "id": "Menyingkirkan Semua Godaan." },
  { "en": "Jangan Mengandalkan Motivasi Saja?", "id": "Bangun Sistem Yang Andal." },
  { "en": "Apa Itu 'Aturan Satu Sentuhan'?", "id": "Tangani Sesuatu Sekali Saja." },
  { "en": "Bagaimana Menerapkan Aturan Satu Sentuhan?", "id": "Putuskan, Delegasikan, Atau Hapus." },
  { "en": "Bagaimana Cara Mengatasi Penolakan Mental?", "id": "Ubah Kata-Kata Anda." },
  { "en": "Ganti 'Saya Harus' Menjadi?", "id": "Saya Bisa." },
  { "en": "Apa Itu 'Teknik Pomodoro'?", "id": "Bekerja Dalam Interval Fokus." },
  { "en": "Bagaimana Cara Menggunakan Teknik Pomodoro?", "id": "Fokus Dua Puluh Lima Menit." },
  { "en": "Apa Itu 'Ritual Pagi'?", "id": "Rangkaian Kebiasaan Di Pagi Hari." },
  { "en": "Mengapa Ritual Pagi Penting?", "id": "Menentukan Suasana Hari Itu." },
  { "en": "Apa Itu 'Ritual Malam'?", "id": "Mempersiapkan Diri Untuk Besok." },
  { "en": "Mengapa Ritual Malam Penting?", "id": "Meningkatkan Kualitas Tidur." },
  { "en": "Apa Itu 'Aturan Tanpa Pengecualian'?", "id": "Tidak Ada Alasan Untuk Melewatkan." },
  { "en": "Kapan Aturan Tanpa Pengecualian Berguna?", "id": "Saat Membangun Kebiasaan Kritis." },
  { "en": "Apa Itu 'Kebiasaan Sudut'?", "id": "Memicu Reaksi Berantai Positif." },
  { "en": "Contoh Kebiasaan Sudut?", "id": "Berolahraga, Meditasi, Membaca." },
  { "en": "Apa Itu 'Tinjauan Mingguan'?", "id": "Merencanakan Dan Mengevaluasi Minggu." },
  { "en": "Apa Tujuan Tinjauan Mingguan?", "id": "Tetap Di Jalur Yang Benar." },
  { "en": "Apa Itu 'Aturan Lima Detik'?", "id": "Bertindak Dalam Lima Detik." },
  { "en": "Bagaimana Aturan Lima Detik Bekerja?", "id": "Mengalahkan Keraguan Diri." },
  { "en": "Apa Itu 'Prinsip Kemajuan'?", "id": "Kemenangan Kecil Mendorong Motivasi." },
  { "en": "Fokus Pada Membuat Kemajuan?", "id": "Sekecil Apapun Setiap Hari." },
  { "en": "Apa Itu 'Efek Hawthorne' Terbalik?", "id": "Kinerja Menurun Saat Diawasi." },
  { "en": "Bagaimana Mengatasi Efek Hawthorne Terbalik?", "id": "Fokus Pada Proses Intrinsik." },
  { "en": "Apa Itu 'Hukum Yerkes-Dodson'?", "id": "Kinerja Dan Gairah." },
  { "en": "Tingkat Stres Optimal Adalah?", "id": "Yang Sedang, Tidak Terlalu Tinggi." },
  { "en": "Apa Itu 'Teori Penentuan Nasib Sendiri'?", "id": "Otonomi, Kompetensi, Keterhubungan." },
  { "en": "Berikan Diri Anda Pilihan?", "id": "Untuk Meningkatkan Otonomi." },
  { "en": "Apa Itu 'Kondisi Puncak'?", "id": "Saat Anda Paling Produktif." },
  { "en": "Identifikasi Dan Manfaatkan Kondisi?", "id": "Puncak Anda." },
  { "en": "Apa Itu 'Pekerjaan Dalam'?", "id": "Tugas Fokus Tanpa Gangguan." },
  { "en": "Jadwalkan Waktu Untuk Pekerjaan?", "id": "Dalam Setiap Hari." },
  { "en": "Apa Itu 'Batching Tugas'?", "id": "Mengelompokkan Tugas Serupa." },
  { "en": "Mengapa Batching Tugas Efektif?", "id": "Mengurangi Peralihan Konteks." },
  { "en": "Apa Itu 'Matriks Eisenhower'?", "id": "Mendesak Versus Penting." },
  { "en": "Fokus Pada Kuadran Apa?", "id": "Penting Tapi Tidak Mendesak." },
  { "en": "Apa Itu 'Mindfulness'?", "id": "Kesadaran Penuh Saat Ini." },
  { "en": "Bagaimana Mindfulness Membantu Kebiasaan?", "id": "Mengenali Petunjuk Dan Keinginan." },
  { "en": "Apa Itu 'Syukur'?", "id": "Menghargai Apa Yang Dimiliki." },
  { "en": "Bagaimana Syukur Membantu?", "id": "Mengubah Perspektif Menjadi Positif." },
  { "en": "Apa Itu 'Aturan Tiga Tindakan'?", "id": "Tulis Tiga Prioritas Utama." },
  { "en": "Fokus Selesaikan Tiga Tindakan?", "id": "Sebelum Melakukan Hal Lain." },
  { "en": "Apa Itu 'Lingkaran Emas'?", "id": "Mengapa, Bagaimana, Apa." },
  { "en": "Mulailah Selalu Dengan Pertanyaan?", "id": "Mengapa Anda Melakukannya." },
  { "en": "Apa Itu 'Pola Pikir Bertumbuh'?", "id": "Percaya Kemampuan Bisa Berkembang." },
  { "en": "Apa Itu 'Pola Pikir Tetap'?", "id": "Percaya Kemampuan Tidak Berubah." },
  { "en": "Adopsi Pola Pikir Apa?", "id": "Pola Pikir Bertumbuh." },
  { "en": "Apa Itu 'Aturan Dua Hari'?", "id": "Beristirahat Setelah Bekerja Keras." },
  { "en": "Istirahat Penting Untuk Apa?", "id": "Pemulihan Dan Konsistensi." },
  { "en": "Apa Itu 'Jurnal Peluru'?", "id": "Sistem Organisasi Fleksibel." },
  { "en": "Bagaimana Jurnal Peluru Membantu?", "id": "Melacak Masa Lalu, Sekarang, Nanti." },
  { "en": "Apa Itu 'Kaizen'?", "id": "Perbaikan Berkelanjutan." },
  { "en": "Fokus Pada Peningkatan Kecil?", "id": "Secara Terus Menerus." },
  { "en": "Apa Itu 'Aturan Sepuluh Menit'?", "id": "Tunda Godaan Sepuluh Menit." },
  { "en": "Bagaimana Aturan Sepuluh Menit Bekerja?", "id": "Memberi Waktu Keinginan Mereda." },
  { "en": "Apa Itu 'Visualisasi Proses'?", "id": "Membayangkan Langkah-Langkah." },
  { "en": "Apa Itu 'Visualisasi Hasil'?", "id": "Membayangkan Hasil Akhir." },
  { "en": "Mana Yang Lebih Efektif?", "id": "Visualisasi Proses." },
  { "en": "Apa Itu 'Pujian Proses'?", "id": "Memuji Usaha Bukan Bakat." },
  { "en": "Puji Usaha Untuk Mendorong?", "id": "Pola Pikir Bertumbuh." },
  { "en": "Apa Itu 'Aturan Satu Persen'?", "id": "Fokus Jadi Lebih Baik." },
  { "en": "Bagaimana Menerapkan Aturan Satu Persen?", "id": "Perbaikan Kecil Setiap Hari." },
  { "en": "Apa Itu 'Waktu Reaktif'?", "id": "Merespon Tuntutan Orang Lain." },
  { "en": "Apa Itu 'Waktu Proaktif'?", "id": "Bekerja Sesuai Prioritas Anda." },
  { "en": "Prioritaskan Waktu Apa?", "id": "Waktu Proaktif." },
  { "en": "Apa Itu 'Blok Waktu'?", "id": "Menjadwalkan Setiap Menit Hari." },
  { "en": "Manfaat Blok Waktu?", "id": "Meningkatkan Fokus Dan Disiplin." },
  { "en": "Apa Itu 'Hari Tema'?", "id": "Mendedikasikan Hari Untuk Tugas Tertentu." },
  { "en": "Manfaat Hari Tema?", "id": "Mendalami Satu Area Fokus." },
  { "en": "Apa Itu 'Pembersihan Digital'?", "id": "Mengurangi Gangguan Digital." },
  { "en": "Mengapa Pembersihan Digital Penting?", "id": "Meningkatkan Fokus Mental." },
  { "en": "Apa Itu 'Teknik Feynman'?", "id": "Jelaskan Konsep Secara Sederhana." },
  { "en": "Bagaimana Teknik Feynman Membantu?", "id": "Memastikan Pemahaman Mendalam." },
  { "en": "Apa Itu 'Jarak Psikologis'?", "id": "Melihat Masalah Dari Jauh." },
  { "en": "Bagaimana Jarak Psikologis Membantu?", "id": "Memberikan Perspektif Obyektif." },
  { "en": "Apa Itu 'Percakapan Sulit'?", "id": "Komunikasi Yang Menantang." },
  { "en": "Bagaimana Menghadapi Percakapan Sulit?", "id": "Fokus Pada Fakta Dan Perasaan." },
  { "en": "Apa Itu 'Aturan Dua Puluh Detik'?", "id": "Tambah Dua Puluh Detik Gesekan." },
  { "en": "Bagaimana Menerapkan Aturan Dua Puluh Detik?", "id": "Membuat Kebiasaan Buruk Sulit." },
  { "en": "Apa Itu 'Kekuatan Tekad'?", "id": "Sumber Daya Mental Terbatas." },
  { "en": "Jangan Bergantung Pada Tekad?", "id": "Andalkan Sistem Anda." },
  { "en": "Apa Itu 'Jeda Strategis'?", "id": "Berhenti Sejenak Sebelum Bertindak." },
  { "en": "Manfaat Jeda Strategis?", "id": "Mencegah Reaksi Impulsif." },
  { "en": "Apa Itu 'Aturan Satu Menit'?", "id": "Lakukan Sesuatu Selama Satu Menit." },
  { "en": "Tujuan Aturan Satu Menit?", "id": "Mengatasi Hambatan Awal." },
  { "en": "Apa Itu 'Papan Visi'?", "id": "Kumpulan Gambar Tujuan Anda." },
  { "en": "Papan Visi Membantu Apa?", "id": "Menjaga Motivasi Tetap Tinggi." },
  { "en": "Apa Itu 'Hukum Ketertarikan'?", "id": "Pikiran Positif Menarik Hasil." },
  { "en": "Hukum Ketertarikan Perlu Didukung?", "id": "Oleh Tindakan Nyata." },
  { "en": "Apa Itu 'Aturan Rantai Kertas'?", "id": "Melacak Rangkaian Keberhasilan." },
  { "en": "Bagaimana Rantai Kertas Bekerja?", "id": "Memberikan Kepuasan Visual." },
  { "en": "Apa Itu 'Efek Proteus'?", "id": "Avatar Digital Mempengaruhi Perilaku." },
  { "en": "Gunakan Avatar Untuk Memperkuat?", "id": "Identitas Yang Diinginkan." },
  { "en": "Apa Itu 'Latihan Negatif'?", "id": "Sengaja Melakukan Kebiasaan Buruk." },
  { "en": "Tujuan Latihan Negatif?", "id": "Meningkatkan Kesadaran." },
  { "en": "Apa Itu 'Prinsip Premack'?", "id": "Gunakan Aktivitas Favorit." },
  { "en": "Bagaimana Prinsip Premack Bekerja?", "id": "Sebagai Ganjaran." },
  { "en": "Apa Itu 'Analisis SWOT' Pribadi?", "id": "Kekuatan, Kelemahan, Peluang, Ancaman." },
  { "en": "Gunakan Analisis SWOT Untuk?", "id": "Pengembangan Diri Strategis." },
  { "en": "Apa Itu 'Misi Pribadi'?", "id": "Pernyataan Tujuan Hidup Anda." },
  { "en": "Misi Pribadi Memberikan Apa?", "id": "Arah Dan Kejelasan." },
  { "en": "Apa Itu 'Puasa Dopamin'?", "id": "Mengurangi Stimulasi Berlebihan." },
  { "en": "Tujuan Puasa Dopamin?", "id": "Mereset Sistem Ganjaran Otak." },
  { "en": "Apa Itu 'Aturan Empat Pembakar'?", "id": "Keluarga, Teman, Kesehatan, Pekerjaan." },
  { "en": "Bagaimana Aturan Empat Pembakar Bekerja?", "id": "Pilih Prioritas Anda." },
  { "en": "Apa Itu 'Aturan Tidak Ada Nol'?", "id": "Lakukan Sesuatu Setiap Hari." },
  { "en": "Manfaat Aturan Tidak Ada Nol?", "id": "Menjaga Momentum Tetap Hidup." },
  { "en": "Apa Itu 'Metode Tumpukan'?", "id": "Fokus Pada Satu Kebiasaan." },
  { "en": "Kapan Menggunakan Metode Tumpukan?", "id": "Saat Memulai Sesuatu Baru." },
  { "en": "Apa Itu 'Jurnal Lima Menit'?", "id": "Latihan Syukur Pagi Malam." },
  { "en": "Manfaat Jurnal Lima Menit?", "id": "Meningkatkan Kesejahteraan Mental." },
  { "en": "Apa Itu 'Efek Plasebo'?", "id": "Keyakinan Mempengaruhi Hasil." },
  { "en": "Percayalah Pada Proses Anda?", "id": "Untuk Meningkatkan Efektivitas." },
  { "en": "Apa Itu 'Pikiran Pemula'?", "id": "Melihat Sesuatu Secara Baru." },
  { "en": "Manfaat Pikiran Pemula?", "id": "Mendorong Kreativitas Dan Belajar." },
  { "en": "Apa Itu 'Aturan Delapan Puluh Dua Puluh'?", "id": "Fokus Pada Aktivitas Kunci." },
  { "en": "Identifikasi Dua Puluh Persen?", "id": "Yang Memberi Hasil Terbesar." },
  { "en": "Apa Itu 'Kebiasaan Mikro'?", "id": "Tindakan Sangat Kecil." },
  { "en": "Manfaat Kebiasaan Mikro?", "id": "Terlalu Kecil Untuk Gagal." },
  { "en": "Apa Itu 'Teori Dorongan'?", "id": "Intervensi Kecil Mengubah Perilaku." },
  { "en": "Gunakan Dorongan Untuk Membuat?", "id": "Pilihan Baik Lebih Mudah." },
  { "en": "Apa Itu 'Aturan Tiga Puluh Hari'?", "id": "Coba Kebiasaan Selama Sebulan." },
  { "en": "Manfaat Aturan Tiga Puluh Hari?", "id": "Memberi Waktu Untuk Formasi." },
  { "en": "Apa Itu 'Latihan Kekuatan Karakter'?", "id": "Fokus Pada Kekuatan Anda." },
  { "en": "Manfaat Latihan Kekuatan Karakter?", "id": "Meningkatkan Kebahagiaan." },
  { "en": "Apa Itu 'Aturan Puncak-Akhir'?", "id": "Mengingat Puncak Dan Akhir." },
  { "en": "Akhiri Kebiasaan Dengan Cara?", "id": "Yang Positif Dan Memuaskan." },
  { "en": "Apa Itu 'Lingkaran Pengaruh'?", "id": "Hal-Hal Yang Bisa Anda Kontrol." },
  { "en": "Fokus Pada Lingkaran Pengaruh?", "id": "Bukan Hal Di Luar Kontrol." },
  { "en": "Apa Itu 'Jeda Kopi Virtual'?", "id": "Membangun Hubungan Jarak Jauh." },
  { "en": "Manfaat Jeda Kopi Virtual?", "id": "Menjaga Koneksi Sosial." },
  { "en": "Apa Itu 'Aturan Lima Kali Mengapa'?", "id": "Menemukan Akar Masalah." },
  { "en": "Tanyakan Mengapa Lima Kali?", "id": "Untuk Memahami Penyebab Utama." },
  { "en": "Apa Itu 'Teknik Sandwich' Umpan Balik?", "id": "Positif, Negatif, Positif." },
  { "en": "Gunakan Teknik Sandwich Untuk?", "id": "Memberi Kritik Konstruktif." },
  { "en": "Apa Itu 'Kebosanan Sadar'?", "id": "Membiarkan Pikiran Mengembara." },
  { "en": "Manfaat Kebosanan Sadar?", "id": "Meningkatkan Kreativitas." },
  { "en": "Apa Itu 'Aturan Tujuh Puluh Dua Jam'?", "id": "Bertindak Atas Ide." },
  { "en": "Bagaimana Aturan Tujuh Puluh Dua Jam Bekerja?", "id": "Mencegah Penundaan Ide." },
  { "en": "Apa Itu 'Sistem Teman'?", "id": "Bekerja Sama Untuk Tujuan." },
  { "en": "Manfaat Sistem Teman?", "id": "Akuntabilitas Dan Dukungan." },
  { "en": "Apa Itu 'Pembersihan Musiman'?", "id": "Merapikan Lingkungan Secara Berkala." },
  { "en": "Manfaat Pembersihan Musiman?", "id": "Menjaga Lingkungan Tetap Optimal." },
  { "en": "Apa Itu 'Prinsip Cermin'?", "id": "Orang Lain Mencerminkan Diri." },
  { "en": "Gunakan Prinsip Cermin Untuk?", "id": "Introspeksi Dan Kesadaran Diri." },
  { "en": "Apa Itu 'Aturan Seratus'?", "id": "Lakukan Sesuatu Seratus Kali." },
  { "en": "Manfaat Aturan Seratus?", "id": "Membangun Kompetensi Dasar." },
  { "en": "Apa Itu 'Peta Pikiran'?", "id": "Alat Visual Untuk Brainstorming." },
  { "en": "Gunakan Peta Pikiran Untuk?", "id": "Mengatur Ide Dan Rencana." },
  { "en": "Apa Itu 'Tantangan Tanpa Keluhan'?", "id": "Berhenti Mengeluh." },
  { "en": "Manfaat Tantangan Tanpa Keluhan?", "id": "Mengubah Pola Pikir Negatif." },
  { "en": "Apa Itu 'Aturan Tiga Kemenangan'?", "id": "Tetapkan Tiga Target Harian." },
  { "en": "Fokus Pada Tiga Kemenangan?", "id": "Untuk Merasa Produktif." },
  { "en": "Apa Itu 'Kotak Waktu'?", "id": "Alokasi Waktu Untuk Tugas." },
  { "en": "Manfaat Kotak Waktu?", "id": "Mencegah Pekerjaan Melebar." },
  { "en": "Apa Itu 'Efek Kemajuan Terlihat'?", "id": "Termotivasi Oleh Kemajuan." },
  { "en": "Buat Kemajuan Anda Terlihat?", "id": "Untuk Menjaga Momentum." },
  { "en": "Apa Itu 'Hukum Trivialitas'?", "id": "Fokus Pada Hal Sepele." },
  { "en": "Hindari Hukum Trivialitas?", "id": "Fokus Pada Yang Penting." },
  { "en": "Apa Itu 'Aturan Tiga Puluh Enam Pertanyaan'?", "id": "Membangun Kedekatan." },
  { "en": "Gunakan Pertanyaan Untuk Memperdalam?", "id": "Hubungan Dengan Orang Lain." },
  { "en": "Apa Itu 'Mode Pesawat Untuk Otak'?", "id": "Waktu Tanpa Gangguan." },
  { "en": "Jadwalkan Waktu Mode Pesawat?", "id": "Untuk Fokus Mendalam." },
  { "en": "Apa Itu 'Jurnal Satu Baris'?", "id": "Menulis Satu Kalimat Sehari." },
  { "en": "Manfaat Jurnal Satu Baris?", "id": "Mudah Dan Konsisten." },
  { "en": "Apa Itu 'Aturan Dua Pizza'?", "id": "Jaga Tim Tetap Kecil." },
  { "en": "Manfaat Aturan Dua Pizza?", "id": "Meningkatkan Efisiensi Komunikasi." },
  { "en": "Apa Itu 'Perayaan Kemenangan Kecil'?", "id": "Mengakui Setiap Kemajuan." },
  { "en": "Rayakan Kemenangan Kecil Untuk?", "id": "Memperkuat Ganjaran." },
  { "en": "Apa Itu 'Aturan Gerbang Masuk'?", "id": "Jangan Bawa Godaan Masuk." },
  { "en": "Terapkan Aturan Gerbang Masuk?", "id": "Di Rumah Dan Kantor." },
  { "en": "Apa Itu 'Sistem Taruhan'?", "id": "Menaruh Uang Pada Tujuan." },
  { "en": "Manfaat Sistem Taruhan?", "id": "Menambah Biaya Kegagalan." },
  { "en": "Apa Itu 'Liburan Mini' Harian?", "id": "Istirahat Singkat Tanpa Teknologi." },
  { "en": "Manfaat Liburan Mini Harian?", "id": "Memulihkan Energi Mental." },
  { "en": "Apa Itu 'Aturan Tiga Napas'?", "id": "Ambil Tiga Napas Dalam." },
  { "en": "Gunakan Tiga Napas Untuk?", "id": "Menjadi Tenang Dan Fokus." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
