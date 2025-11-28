# OrderKuota

## ⚠️ PERHATIAN - CARI API KEY

Untuk mendapatkan API Key, ikuti langkah berikut:

### 🔑 Dapatkan API Key dari Bot Telegram:
1. **Buka Telegram** dan cari bot: `@orkutin_bot`
2. **Start bot** tersebut
3. **Tunggu INLINE KEYBOARD** muncul di bawah chat
4. **Klik tombol "Generate API Key"** atau "Buat API Key"
5. **Salin API Key** yang diberikan oleh bot
6. **Simpan API Key** dengan aman

## 🚀 Fitur

### 🔐 Autentikasi & Keamanan
- ✅ Login dengan username/password + OTP
- ✅ Sistem API Key dengan Bearer Token
- ✅ Validasi API Key real-time

### 💰 Manajemen Akun
- ✅ Informasi akun lengkap
- ✅ Detail saldo QRIS dan reguler
- ✅ Data merchant QRIS

### 💳 Transaksi & Mutasi
- ✅ Riwayat transaksi QRIS lengkap
- ✅ Filter mutasi berdasarkan tanggal
- ✅ Status transaksi real-time

### ℹ️ INFORMASI UNTUK ANDROID 
Jangan menginstall di scdard karena 100% tidak akan berfungsi

## 📥 INSTALASI

```bash
# Update package termux
pkg update && pkg upgrade -y

# Install python dan git
pkg install python -y
pip install requests
pkg install git -y

# Download script order-kuota
git clone https://github.com/ahhhabang/order-kuota.git

# Masuk ke directory
cd order-kuota

# Jalankan aplikasi
python run.py
