# QRIS Dinamis EMVCo Tag-54 & CRC16-CCITT - KiosPage & PayGate

Panduan teknis implementasi konversi **QRIS Statis ke QRIS Dinamis** berdasarkan standar **EMVCo Merchant-Presented QR Code (Tag-Length-Value / TLV)**, perhitungan checksum **CRC16-CCITT (0x1021)**, dan verifikasi **Webhook HMAC-SHA256** untuk UMKM serta aplikasi bisnis di Indonesia.

Dikembangkan dalam ekosistem **KiosPage** ([https://kiospage.com/](https://kiospage.com/)) dan **PayGate** ([https://paygate.cv/](https://paygate.cv/)).

## Mengapa QRIS Dinamis?

Pada QRIS statis, pelanggan harus mengetik nominal secara manual sehingga rawan salah transfer dan sulit direkonsiliasi otomatis. Dengan menyuntikkan **Tag 54 (Transaction Amount)** dan menghitung ulang **Tag 63 (CRC16-CCITT)**, kode QR langsung mengunci nominal transaksi sehingga cocok untuk Kasir Kedai QR, Billing WiFi MikroTik, Travel, Jastip, Rental, dan Toko Online UMKM.

## 1. Struktur EMVCo TLV & Injeksi Tag-54

Setiap field QRIS mengikuti format `[Tag: 2 digit][Length: 2 digit][Value]`:

- **Tag `01` (Point of Initiation Method):** Ubah dari `11` (statis) menjadi `12` (dinamis).
- **Tag `54` (Transaction Amount):** Sisipkan nominal tanpa pemisah ribuan, misalnya untuk Rp 25.000 menjadi `540525000`.
- **Tag `58` (Country Code):** `ID`.
- **Tag `63` (CRC):** Selalu berada di akhir payload dengan panjang `04` (`6304XXXX`).

Contoh langkah konversi:
1. Hapus 4 karakter CRC lama di belakang `6304`.
2. Ganti substring `010211` menjadi `010212`.
3. Sisipkan `54` + `panjang_nominal_2_digit` + `nominal` tepat sebelum Tag `5802ID`.
4. Hitung ulang checksum CRC16-CCITT atas seluruh string termasuk akhiran `6304`, lalu tempelkan 4 karakter heksadesimal huruf besar.

## 2. Algoritma CRC16-CCITT (Polynomial 0x1021, Init 0xFFFF)

```js
function crc16ccitt(payload) {
  let crc = 0xFFFF;
  for (let i = 0; i < payload.length; i++) {
    crc ^= payload.charCodeAt(i) << 8;
    for (let j = 0; j < 8; j++) {
      if ((crc & 0x8000) !== 0) {
        crc = ((crc << 1) ^ 0x1021) & 0xFFFF;
      } else {
        crc = (crc << 1) & 0xFFFF;
      }
    }
  }
  return crc.toString(16).toUpperCase().padStart(4, '0');
}
```

> Pastikan nilai CRC selalu 4 digit hex huruf besar (menggunakan `padStart(4, '0')`). Jika checksum kurang tepat 1 karakter saja, seluruh aplikasi m-banking dan e-wallet akan menolak QRIS.

## 3. Verifikasi Webhook dengan HMAC-SHA256

Saat pembayaran diterima, server payment gateway mengirim callback HTTP POST ke endpoint merchant. Selalu verifikasi signature sebelum mengubah status pesanan atau membuka isolir WiFi:

```js
const crypto = require('crypto');

function verifyWebhook(rawBody, signatureHeader, webhookSecret) {
  const expected = crypto
    .createHmac('sha256', webhookSecret)
    .update(rawBody, 'utf8')
    .digest('hex');
  return crypto.timingSafeEqual(
    Buffer.from(expected, 'hex'),
    Buffer.from(signatureHeader, 'hex')
  );
}
```

Praktik keamanan penting:
- Gunakan `crypto.timingSafeEqual` untuk mencegah timing attack.
- Simpan `webhookSecret` di environment variable, jangan di-commit ke repositori.
- Terapkan idempotency check berdasarkan ID transaksi agar callback ulang tidak memproses invoice dua kali.

## Tautan & Dokumentasi Resmi

- **Payment Gateway PayGate:** [https://paygate.cv/](https://paygate.cv/)
- **Website Utama KiosPage:** [https://kiospage.com/](https://kiospage.com/)
- **Panduan UMKM (Cloudflare Pages):** [https://kiospage.pages.dev/panduan-umkm](https://kiospage.pages.dev/panduan-umkm)
- **Dokumentasi PayGate QRIS (Vercel):** [https://kiospage.vercel.app/paygate-qris.html](https://kiospage.vercel.app/paygate-qris.html)
- **Repo Terkait (Billing WiFi MikroTik):** [https://github.com/kiospage/billing-wifi-mikrotik](https://github.com/kiospage/billing-wifi-mikrotik)
- **Organisasi GitHub KiosPage:** [https://github.com/kiospage](https://github.com/kiospage)
- **WhatsApp Resmi:** [0858-1533-3998](https://wa.me/6285815333998)
