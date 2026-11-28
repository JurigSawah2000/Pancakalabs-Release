# 📦 PancakaLabs — Official Software Releases & Binary Distribution

Repositori resmi penyimpanan berkas rilis biner, installer paket (*Standalone Setup*), dan distribusi perangkat lunak di ekosistem **PancakaLabs**.

Semua berkas yang dipublikasikan di repositori ini telah melalui proses kompilasi otomatis (*build pipeline*), pengujian performa, dan siap digunakan untuk kebutuhan operasional maupun lingkungan produksi.

---

## 📥 Daftar Installer & Rilis Resmi

Unduh berkas instalasi terbaru melalui tabel di bawah ini atau melalui menu **[Releases](../../releases)** di GitHub:

| Aplikasi | Versi Terbaru | Tipe Berkas | Ukuran | Tautan Unduhan |
| :--- | :---: | :---: | :---: | :--- |
| **CBT-GoExa** | `v1.3.3` | `.exe` (Setup) | ~300 MB | [⬇️ Unduh Installer](https://www.mediafire.com/file/jnmekxr95mql455/Ujianku-CBT-Setup-v1.3.3.exe/file) • [GitHub Releases](../../releases) |
| **KONEKA-LINK** | `v1.2.1` | `.exe` (Setup) | ~50 MB | [⬇️ Unduh Installer](https://www.mediafire.com/file/uw4359x5mxma5y6/KONEKA-LINK_Setup.exe/file) • [GitHub Releases](../../releases) |
| **TPKS Client** | `v2.1.0` | `.msi` (Setup) | ~150 MB | [⬇️ Unduh Installer](../../releases) |
| **TPS-DIGITAL** | `v1.3.3` | `.exe` (Setup) | - | *Segera Dirilis* |
| **Fravio Photobooth** | `v1.0.0` | `.exe` (Setup) | - | *Segera Dirilis* |

---

## 🛠️ Panduan Pemasangan Umum

1. **Unduh Berkas:** Pilih aplikasi yang dibutuhkan dari tabel di atas atau buka halaman **[Releases](../../releases)**.
2. **Jalankan Instalasi:** Klik 2x pada file installer (`.exe` atau `.msi`).
3. **Ikuti Wizard:** Ikuti panduan di layar hingga instalasi selesai. Shortcut akan otomatis dibuat di desktop.

---

## 🔒 Verifikasi Integritas Berkas (SHA-256 Checksum)

Untuk memastikan keaslian berkas dan memastikan file tidak mengalami kerusakan (*corrupted*) saat proses pengunduhan, Anda dapat memeriksa nilai hash SHA-256 menggunakan PowerShell di Windows:

```powershell
Get-FileHash -Path ".\NamaBerkasInstaller.exe" -Algorithm SHA256
```

Bandingkan nilai hash yang dihasilkan dengan informasi hash yang tertera pada catatan rilis resmi di GitHub Releases.

---

## 📞 Layanan & Dukungan Pelanggan

Untuk informasi produk, pembelian lisensi resmi, atau bantuan teknis operasional:

* **Website Resmi:** [https://pancakalabs.my.id](https://pancakalabs.my.id)
* **Pusat Bantuan & Layanan:** Hubungi kontak resmi melalui menu bantuan di portal [pancakalabs.my.id](https://pancakalabs.my.id)

---

<sub>© 2025–2026 <b><a href="https://pancakalabs.my.id">PancakaLabs</a></b>. Seluruh Hak Cipta Dilindungi. Solusi Perangkat Lunak Mandiri, Cepat, dan Andal.</sub>
