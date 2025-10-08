<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Toko komputer - Sentra Niaga Komputer</title>
  <meta name="description" content="Sentra Niaga Komputer" />
  <style>
    :root {
      --accent: rgb(19, 0, 187);
      --bg: #f7f7f8;
      --card: #fff;
      --muted: #666;
    }
    * { box-sizing: border-box; }
    body {
      font-family: Inter, ui-sans-serif, system-ui, Segoe UI, Roboto, "Helvetica Neue", Arial;
      line-height: 1.5;
      margin: 0;
      background: var(--bg);
      color: #111;
    }
    .container { max-width: 1000px; margin: 28px auto; padding: 0 18px; }
    header { display: flex; align-items: center; justify-content: space-between; padding: 18px 0; }
    .logo { display: flex; align-items: center; gap: 12px; }
    .logo img { height: 44px; }
    nav ul { list-style: none; padding: 0; margin: 0; display: flex; gap: 14px; flex-wrap: wrap; }
    nav a { color: var(--muted); text-decoration: none; font-weight: 600; }
    .hero {
      background: linear-gradient(180deg, rgba(11, 102, 51, 0.06), transparent);
      padding: 26px;
      border-radius: 12px;
      margin: 18px 0;
    }
    .hero h1 { margin: 0 0 8px; font-size: 28px; }
    .tags { color: rgb(0, 3, 187); font-size: 13px; margin-bottom: 12px; }
    .grid { display: grid; grid-template-columns: 1fr 320px; gap: 18px; }
    .card {
      background: var(--card);
      padding: 18px;
      border-radius: 10px;
      box-shadow: 0 6px 18px rgba(12,20,30,0.04);
    }
    .section h2 { margin-top: 0; }
    ul.pl { padding-left: 18px; }
    .contact { display: flex; flex-direction: column; gap: 6px; }
    footer { margin-top: 22px; padding: 14px 0; color: var(--muted); text-align: center; }

    /* --- Tambahan CSS untuk Table --- */
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 12px 0;
      font-size: 14px;
    }
    th, td {
      border: 1px solid #ddd;
      padding: 10px 12px;
      text-align: left;
      vertical-align: top;
    }
    th {
      background: var(--accent);
      color: white;
      font-weight: 600;
      text-align: center;
    }
    tr:nth-child(even) { background: #f9f9f9; }
    tr:hover { background: #f1f1ff; }
    @media (max-width:900px) {
      .grid { grid-template-columns: 1fr; }
      .hero h1 { font-size: 22px; }
      table { font-size: 13px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">
        <img src="https://madhava.id/wp-content/uploads/2023/11/madhava-logo.png" alt="Madhava" onerror="this.style.display='none'" />
        <div>
          <div style="font-weight:700">Sentra Niaga Komputer</div>
          <small style="color:var(--muted)">Konsultan IT, Kelengkapan Komputer & Keamanan Siber</small>
        </div>
      </div>
      <nav>
        <ul>
          <li><a href="#tags">Jasa Kami</a></li>
          <li><a href="#who">Mengapa Sentra niaga</a></li>
          <li><a href="#process-methods">Proses</a></li>
          <li><a href="#faq">FAQ</a></li>
          <li><a href="#contact">Kontak</a></li>
        </ul>
      </nav>
    </header>

    <section class="hero card">
      <div class="tags">Sentra Niaga Komputer</div>
      <h1>Jasa Reparasi Komputer / Jual / Beli Sparepart Komputer</h1>
      <p>Jasa reparasi Komputer yang mengutamakan kerja cepat, efisien, jujur, dan amanah</p>
    </section>

    <div class="grid">
      <main>
        <!-- WHY -->
        <section id="why" class="card section">
          <h2>Melayani apa saja?</h2>
          <ul class="pl">
            <li><strong>Solusi Jual Beli Komputer Baru & Bekas</strong> — Menyediakan katalog lengkap PC, Laptop, komponen, dan aksesoris terbaru, serta unit second berkualitas dengan harga bersaing.</li>
            <li><strong>Layanan Tukar-Tambah (Trade-in) Mudah</strong> — Memfasilitasi pelanggan untuk menjual atau menukar perangkat lama mereka dengan unit baru/upgrade, memastikan penghargaan.</li>
            <li><strong>Diagnosa dan Reparasi Profesional</strong> — Deteksi dini kerusakan (hardware dan software) untuk meminimalisir kegagalan sistem, serta menyediakan perbaikan bergaransi.</li>
            <li><strong>Peningkatan Efisiensi & Kinerja Perangkat</strong> — Layanan upgrade komponen, optimasi sistem operasi, dan pembersihan menyeluruh untuk memaksimalkan kecepatan dan umur pakai perangkat Anda.</li>
            <li><strong>Laporan Servis Komprehensif</strong> — Setiap perbaikan disertai laporan teknis yang mudah dipahami, mencakup rincian kerusakan, suku cadang yang diganti, dan rekomendasi teknis untuk perawatan di masa mendatang.</li>
          </ul>
        </section>

        <!-- WHO -->
        <section id="who" class="card section" style="margin-top:16px">
          <h2>Mengapa Sentra Niaga</h2>
          <h4>Kami bukan sekadar toko komputer, kami adalah Pusat Solusi Teknologi Terintegrasi Anda. Berikut adalah keunggulan yang membuat kami berbeda:</h4>
          <ul class="pl">
            <li><strong>Lengkap 3-in-1:</strong> Kami mengintegrasikan Jual Beli, Tukar-Tambah, dan Reparasi Bergaransi dalam satu tempat. Hemat waktu dan tenaga Anda.</li>
            <li><strong>Jaminan Transparansi:</strong> Harga jujur tanpa biaya tersembunyi. Anda juga dapat melacak status servis perangkat Anda secara online kapan saja.</li>
            <li><strong>Kualitas & Keahlian:</strong> Kami hanya menggunakan komponen asli, dan semua perangkat ditangani oleh teknisi berpengalaman dengan garansi penuh.</li>
            <li><strong>PC Kustom Terbaik:</strong> Kami merakit PC sesuai kebutuhan (bukan sekadar stok), memastikan kompatibilitas dan kinerja optimal untuk budget Anda.</li>
          </ul>
        </section>

        <!-- PROSES -->
        <section id="process-methods" class="card section">
          <h2>Metode & Proses Layanan</h2>
          <p>Kami membagi proses layanan utama kami menjadi tiga alur kerja yang jelas:</p>

          <h3>A. Proses Jual (Pembelian Produk Baru/Bekas)</h3>
          <table>
            <thead>
              <tr><th>Tahap</th><th>Metode & Proses</th><th>Keterangan</th></tr>
            </thead>
            <tbody>
              <tr><td>1. Pemilihan Produk</td><td>Pelanggan menelusuri katalog online dengan filter.</td><td>Fitur perbandingan produk tersedia.</td></tr>
              <tr><td>2. Kustomisasi</td><td>Gunakan PC Builder untuk memilih komponen.</td><td>Kompatibilitas divalidasi otomatis.</td></tr>
              <tr><td>3. Pembayaran</td><td>Checkout online.</td><td>Transfer Bank, E-Wallet, Kartu Kredit.</td></tr>
              <tr><td>4. Pengiriman</td><td>QC & pengemasan aman.</td><td>Garansi resmi/garansi toko.</td></tr>
            </tbody>
          </table>

          <h3>B. Proses Layanan Reparasi (Servis)</h3>
          <table>
            <thead>
              <tr><th>Tahap</th><th>Metode & Proses</th><th>Keterangan</th></tr>
            </thead>
            <tbody>
              <tr><td>1. Pengajuan</td><td>Isi form online atau drop off.</td><td>Dapat nomor servis unik.</td></tr>
              <tr><td>2. Diagnosa</td><td>Pemeriksaan unit.</td><td>1–3 hari kerja.</td></tr>
              <tr><td>3. Konfirmasi</td><td>Estimasi biaya disampaikan.</td><td>Lanjut servis setelah setuju.</td></tr>
              <tr><td>4. Perbaikan</td><td>Penggantian komponen & uji coba.</td><td>Status bisa dicek online.</td></tr>
              <tr><td>5. Selesai</td><td>Pengambilan unit & garansi.</td><td>Garansi 1–3 bulan.</td></tr>
            </tbody>
          </table>

          <h3>C. Proses Beli Bekas / Tukar-Tambah</h3>
          <table>
            <thead>
              <tr><th>Tahap</th><th>Metode & Proses</th><th>Keterangan</th></tr>
            </thead>
            <tbody>
              <tr><td>1. Pengajuan Online</td><td>Isi formulir jual/tukar tambah.</td><td>Data harus lengkap.</td></tr>
              <tr><td>2. Penilaian Awal</td><td>Estimasi harga 24 jam.</td><td>Belum final.</td></tr>
              <tr><td>3. Verifikasi</td><td>Unit diperiksa fisik.</td><td>Harga final ditentukan.</td></tr>
              <tr><td>4. Pembayaran</td><td>Transfer atau potongan harga produk baru.</td><td>Transparan & cepat.</td></tr>
            </tbody>
          </table>
        </section>

        <!-- FAQ -->
        <section id="faq" class="card section">
          <h2>Pertanyaan Umum (FAQ)</h2>

          <h3>Umum & Pembelian</h3>
          <table>
            <tr><td><strong>Q:</strong> Apakah produk bergaransi?</td><td><strong>A:</strong> Ya. Produk baru garansi resmi, bekas garansi toko.</td></tr>
            <tr><td><strong>Q:</strong> Bisa merakit PC kustom?</td><td><strong>A:</strong> Bisa, gunakan PC Builder.</td></tr>
            <tr><td><strong>Q:</strong> Metode pembayaran?</td><td><strong>A:</strong> Transfer, Kartu Kredit, E-Wallet.</td></tr>
          </table>

          <h3>Layanan Reparasi</h3>
          <table>
            <tr><td><strong>Q:</strong> Lama diagnosa?</td><td><strong>A:</strong> 1–3 hari kerja.</td></tr>
            <tr><td><strong>Q:</strong> Biaya diagnosa?</td><td><strong>A:</strong> Gratis jika lanjut servis.</td></tr>
            <tr><td><strong>Q:</strong> Cara cek status?</td><td><strong>A:</strong> Gunakan Nomor Servis di halaman cek status.</td></tr>
          </table>

          <h3>Beli Bekas / Tukar-Tambah</h3>
          <table>
            <tr><td><strong>Q:</strong> Bagaimana menentukan harga?</td><td><strong>A:</strong> Berdasarkan spesifikasi, kondisi, kelengkapan.</td></tr>
            <tr><td><strong>Q:</strong> Harus datang langsung?</td><td><strong>A:</strong> Tidak, bisa online.</td></tr>
          </table>
        </section>
      </main>

      <aside class="card" id="contact">
        <h3>Hubungi Kami</h3>
        <div class="contact">
          <div><strong>Telpon / Whatsapp:</strong> <a href="https://api.whatsapp.com/send?phone=62811994123">+62 811 994 123</a></div>
          <div><strong>Email:</strong> <a href="mailto:hazel.wendy19@gmail.com">hazel.wendy19@gmail.com</a></div>
          <div><strong>Alamat:</strong> Bekasi, Jawa Barat</div>
          <div><strong>Jam Kerja:</strong> Senin - Jumat 09:00 - 17:00</div>
        </div>

        <hr style="margin:12px 0" />
        <h4>Layanan Populer</h4>
        <ul>
          <li>Reparasi Komputer</li>
          <li>Jual Beli Sparepart Komputer</li>
          <li>Diagnosa Masalah</li>
        </ul>

        <a href="#contact" style="display:inline-block;margin-top:12px;padding:10px 12px;border-radius:8px;border:1px solid #e6f6ef;text-decoration:none;font-weight:700">Dapatkan Konsultasi</a>
      </aside>
    </div>

    <footer>
      <small>© 2025 Sentra Niaga Komputer · All Rights Reserved</small>
    </footer>
  </div>
</body>
</html>
