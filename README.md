# 🧩 Soundness Knight Tour – GitHub Guide

Panduan ini membantu Anda memperbarui dan menyiapkan **Soundness CLI** untuk menjalankan atau mengirimkan *proof* dengan benar.  
Ikuti **Option 1** terlebih dahulu. Jika Anda masih mengalami error, lanjutkan ke **Option 2**.

---

## ⚙️ Option 1: Update CLI (Umum)

Jika CLI Anda belum diperbarui, jalankan perintah berikut di terminal:

```bash
# Update Soundness CLI
curl -sSL https://raw.githubusercontent.com/soundnesslabs/soundness-layer/main/soundnessup/install | bash

# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs/ | sh

# Muat ulang bash
source ~/.bashrc

# Instal dan perbarui soundnessup
soundnessup install
soundnessup update
```

✅ **Setelah update berhasil**, lanjutkan dengan mengirimkan *proof* Anda.

---

## 🧰 Option 2: Fix Error (PC & VPS)

Jika Anda masih mendapatkan error setelah update, ikuti langkah berikut:

```bash
# Bersihkan terminal
clear

# Update CLI kembali
curl -sSL https://raw.githubusercontent.com/soundnesslabs/soundness-layer/main/soundnessup/install | bash

# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs/ | sh

# Muat ulang konfigurasi shell
source ~/.bashrc

# Instal dan perbarui Soundness CLI
soundnessup install
soundnessup update
```

---

## 📁 Navigasi ke Direktori Proyek

```bash
cd soundness-layer/soundness-cli
```

Jika Anda sudah berada di direktori proyek, langsung lanjut ke langkah berikut.

---

## 🔄 Pull Update Terbaru

```bash
git pull
```

---

## 🧱 Reinstall Path

```bash
cargo install --path .
```

---

## ✅ Verifikasi Instalasi

```bash
soundness-cli --version
```

Atau jalankan:

```bash
cargo run
```

---

## 🎯 Setelah Update

Setelah semua langkah berhasil dilakukan, lanjutkan untuk **mengirimkan proof Anda** sesuai instruksi proyek.

---

**Made with 🔷 by Soundness Labs Community**
