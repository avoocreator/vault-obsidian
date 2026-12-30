---
banner: "https://i.pinimg.com/originals/0a/7b/e7/0a7be7b9f24ce4dd9f6243476d03cf98.gif"
banner_y: 0.244
cssclasses:
  - fundamental-banner-fade
---
# BAB 01 - PENGENALAN HTML
---
## 1.1 Apa itu HTML ?
HTML (*HyperText Markup Language*) adalah bahasa markup standar yang digunakan untuk membuat dan menyusun struktur konten pada halaman web.
HTML memungkinkan developer menentukan bagian-bagian yang terdapat dalam sebuah halaman website, seeprti:
- Judul dan subjudul.
- Paragraf dan teks.
- Gambar dan ilustrasi.
- Tautan dan hyperlink.
- Tabel dan daftar.
- Formulir input.
- Video dan audio.
- Struktur navigasi dan konten website.
Sederhananya, HTML memberi tahu browser mengenai jenis dan struktur konten yang harus ditampilkan.
**Contoh sederhana :**
```html
<h1>Belajar HTML</h1>
<p>
	HTML merupakan fondasi pengembangan website
</p>
```
Browser memahami teks pertama merupakan judul utama karena dibungkus menggunakan elemen ```<h1?```, sedangkan teks kedua merupakan paragraf karena menggunakan ```<p>```.

**==🟠Mengapa HTML disebut bahasa markup ?==**
Kita perlu membedakan bahasa markup dengan bahasa pemrograman.
Bahasa markup digunakan untuk memberikan penanda pada konten agar struktur dan maknanya dapat dikenali. Sementara itu, bahasa pemrograman digunakan untuk menyusun instruksi, logika, dan proses komputasi.
**Contohnya :**

| **Aspek**          | **HTML**                 | **Programming Language**         |
| ------------------ | ------------------------ | -------------------------------- |
| Tujuan             | Menyusun struktur konten | Menjalankan instruksi dan logika |
| Karakteristik      | Markup                   | Pemrograman                      |
| Logika percabangan | Tidak secara native      | Ya                               |
| Perulangan         | Tidak secara native      | Ya                               |
| Contoh             | HTML                     | JavaScript, Python, C++          |
**Kesimpulan :** HTML bukan bahasa pemrograman, melainkan bahasa markup yang digunakan untuk membentuk struktur dan makna dokumen web.

---
## 1.2 Sejarah perkembangan HTML
HTML dikembangkan oleh Tim Berners-Lee ketika bekerja di CERN, sebuah organisasi penelitian ilmiah di Eropa.
HTML menjadi salah satu pondasi World Wide Web, yaitu sistem yang memungkinkan dokumen saling terhubung melalui *hyperlink*.

**==🔴Timeline Perkembangan HTML==**

| **Tahun** | **Perkembangan**           | **Keterangan**                                                    |
| --------- | -------------------------- | ----------------------------------------------------------------- |
| 1989      | Konsep WWW                 | Usulan sistem informasi berbasis *hypertext*                      |
| 1991      | HTML awal                  | Dokumen web sederhana mulai digunakan                             |
| 1995      | HTML 2.0                   | Spesifikasi formal HTML                                           |
| 1997      | HTML 3.2                   | Dukungan tabel dan berbagai elemen baru                           |
| 1997      | HTML 4.0                   | Peningkatan struktur, *stylesheet*, dan *scripting*               |
| 1999      | HTML 4.01                  | Penyempurnaan HTML 4.0                                            |
| 2000      | XHTML 1.0                  | HTML dengan aturan sintaks XML                                    |
| 2014      | HTML5                      | Tonggak penting perkembangan web modern                           |
| 2019      | Kesepakatan W3C dan WHATWG | *WHATWG Living Standard* menjadi dasar pengembangan berkelanjutan |

**==🔵Evolusi kemampuan HTML==**
![[Pasted image 20261205130359.png]]**Catatan teknis :** HTML5 masih sering digunakan sebagai istilah untuk menyebut HTML modern. Namun, HTML saat ini dikembangkan melalui WHATWG Living Standard, bukan melalui rangkaian versi bernomor seperti HTML6 atau HTML7.

---
## 1.3 HTML, CSS, dan JavaScript
Dalam pengembangan website, terdapat tiga teknologi fundamental yang hampir selalui kita temui.
Ketiganya memiliki tanggung jawab yang berbeda, tetapi saling melengkapi.

| ![[Pasted image 20261205134737.png\|255]] | ![[Pasted image 20261205134821.png\|299]] | ![[Pasted image 20261205134845.png\|261]] |
| :---------------------------------------: | :---------------------------------------: | :---------------------------------------: |
|                 **HTML**                  |                  **CSS**                  |              **JavaScript**               |
### A. HTML
HTML menentukan struktur dan makna konten.
```html
<h1>Selamat Datang</h1>
<p>Ini website pertama saya</p>
<button>Klik disini</h1>?
```
### B. CSS
CSS mengatur tampilan elemen HTML, seperti warna, ukuran, jarak, dan layout.
```css
h1 {
	color: navy;
	font-size: 32px;
}

P {
color: gray;
}
```
### JavaScript
JavaScript mengatur perilaku dan interaksi halaman.
```js
const button = document.quesrySelector("button");

button.addEventListener("click", function () {
	alert("Tombol berhasil diklik");
});
```

**==🟠Perbandingan tanggung jawab==**

| **Kemampuan**     | **HTML**                | **CSS**     | **JavaScript**     |
| ----------------- | ----------------------- | ----------- | ------------------ |
| Membuat struktur  | Ya                      | Tidak       | Dapat memanipulasi |
| Mengatur warna    | Tidak                   | Ya          | Dapat mengubah     |
| Mengatur layout   | Struktur konten         | Ya          | Dapat mengubah     |
| Membuat interaksi | Elemen interaktif dasar | Efek visual | Ya                 |
| Manipulasi DOM    | Tidak                   | Tidak       | yA                 |
**Hal penting :** Website modern tidak harus menggunakan JavaScript untuk setiap halaman. HTML dan CSS saja sudah cukup untuk membuat website statis yang berfungsi.

---
## 1.4 Bagaimana Website Bekerja?
Untuk memahami HTML secara menyeluruh, kita perlu mengetahui bagaimana browser mengubah dokumen HTML menjadi halaman yang dapat dilihat pengguna.
### A. Apa itu browser ?
Browser adalah perangkat lunak yang digunakan untuk mengakses dan menampilkan konten dari World Wide Web.
Contoh browser :
- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari
- Brave
Browser bertugas mengambil resource, memproses HTML, CSS, JavaScript, dan menampilkan hasilnya.
### B. Proses rendering HTML
Ketika browser membuka dokumen HTML, terdapat beberapa tahapan pemrosesan.
![[Pasted image 20261205143148.png]]

**==🟢Penjelasan setiap tahap==**
1. **HTML Parsing :** Browser membaca dan memproses sintaks HTML.
2. **DOM Construction :** Browser membangun struktur DOM.
3. **CSS Processing :** Browser membaca *stylesheet*.
4. **Style Calculation :** Browser menentukan gaya yang berlaku pada elemen.
5. **Layout :** Browser menghitung posisi dan ukuran elemen.
6. **Painting :** Browser menggambar elemen.
7. **Compositing :** Browser menggabungkan berbagai layer menjadi tampilan akhir.
### C. Memahami DOM
DOM merupakan singkatan dari *Document Object Model*.
Dom adalah representasi dokumen HTML dalam bentuk struktur objek yang tersusun secara hierarkis.

Misalnya, kita mempunyai kode berikut:
```html
<html>
	<body>
		<h1>Hello World</h1>
		<p>Belajar HTML</p>
	</body>
</html>
```
Browser membentuk struktur seperti berikut:
```
Document
   |
   └── html
        |
        └── body
             |
             ├── h1
             |    └── "Hello World"
             |
             └── p
                  └── "Belajar HTML"
```

>[!note] Mengapa DOM penting ?
Karena JavaScript dapat mengakses, membaca, dan memanipulasi elemen melalui DOM API.
Contohnya, JavaScript dapat mengubah teks heading tanpa harus menulis ulang seluruh dokumen HTML.

---
## 1.5 Client, Server, dan HTTP
Ketika mengakses website melalui internet, browser dan server saling berkomunikasi.
Ada tiga konsep utama yang perlu dipahami.
1. **Client** adalah perangkat atau aplikasi yang meminta *resource*. Dalam konteks website, browser bertindak sebagai client.
2. **Server** adalah sistem yang menyediakan *resource* atau layanan kepada client. Server dapat menyimpan dan menyediakan HTML, CSS, JavaScript, gambar, serta data lainnya.
3. **HTTP** adalah protokol komunikasi yang digunakan untuk pertukaran pesan antara client dan server.

**==🔴Diagram Komunikasi==**
![[Pasted image 20261205204713.png]]

**Contoh HTTP Request**
```http
GET /index.html HTTP/1.1
Host: example.com
```
Artinya browser meminta resource ```index.html``` dari server ```example.com```.

**Contoh respon server**
```http
HTTP/1.1 200 OK
Content-Type: text/html
```
Status ```200 OK``` menunjukkan bahwa permintaan berhasil dipenuhi.

**==🟡HTTP Status Code==**

| **Kode** | **Keterangan**        |
| :------: | --------------------- |
|   200    | OK                    |
|   301    | Moved Permanently     |
|   302    | Found / Redirect      |
|   400    | Bad Request           |
|   401    | Unauthorized          |
|   403    | Forbidden             |
|   404    | Not Found             |
|   500    | Internal Server Error |
|   502    | Bad Gateway           |
|   503    | Service Unavailable   |
**==🟢HTTP vs HTTPS==**

| **HTTP**                      | **HTTPS**                          |
| ----------------------------- | ---------------------------------- |
| Tidak menggunakan TLS         | Menggunakan TLS                    |
| Tidak memberikan enkripsi TLS | Komunikasi dilindungi enkripsi TLS |
| Umumnya port 80               | Umumnya port 443                   |
HTTP memberikan perlindungan terhadap komunikasi browser dan server, tetapi tidak otomatis menjamin bahwa website tersebut terpercaya.

---
## 1.6 *HTML Living Standard*
*HTML Living Standard* merupakan spesifikasi HTML yang dikembangkan secara berkelanjutan oleh WHATWG. Standar ini mendefinisikan bagaimana dokumen HTML ditulis, diproses, dan diinterpretasikan oleh browser. 

**Mengapa disebut Living Standard ?**
Karena spesifikanya terus diperbaharui mengikuti perkembangan teknologi web.
Berbeda dengan gambaran versi tradisional:
```
HTML 4
  |
  v
HTML 5
  |
  v
HTML 6
  |
  v
HTML 7
```
Pengembangan HTML modern lebih tepat digambarkan sebagai:
```
HTML LIVING STANDARD
        |
        +-- Pembaruan spesifikasi
        |
        +-- Penyempurnaan fitur
        |
        +-- Perbaikan kompatibilitas
        |
        +-- Standarisasi perilaku browser
```
---
## 1.7 Fungsi HTML dalam Web Development
HTML mempunyai beberapa fungsi utama dalam pengembangan website.

| **Fungsi**        | **Contoh**                   |
| ----------------- | ---------------------------- |
| Struktur konten   | Heading, paragraph           |
| Navigasi          | Hyperlink                    |
| Media             | Image, audio, video          |
| Pengumpulan data  | Form dan input               |
| Penyajian data    | Table dan list               |
| Struktur semantik | Header, main article, footer |
| Accessibility     | Label dan alt text           |
| SEO               | Heading dan metadata         |
Sebagai contoh, sebuha website sekolah dapat mempunyai struktur:
```
WEBSITE SEKOLAH
      |
      +-- HEADER
      |     +-- Logo
      |     +-- Nama Sekolah
      |
      +-- NAVIGATION
      |     +-- Beranda
      |     +-- Profil
      |     +-- Akademik
      |     +-- Kontak
      |
      +-- MAIN CONTENT
      |     +-- Berita
      |     +-- Pengumuman
      |     +-- Informasi Akademik
      |
      +-- FOOTER
            +-- Alamat
            +-- Kontak
```
Struktur tersebut nantinya dapat diterjemahkan menjadi elemen HTML.

---
# BAB 02 - PERSIAPAN LINGKUNGAN PENGEMBANGAN
---
## 2.1 Mengenal *Development Environment*
Development environment merupaka lingkungan keja yang digunakan developer untuk menulis, mengelola, menjalankan, dan menguji kode.

Dalam pembelajaran HTML, kita membutuhkan beberapa perangkat dasar:

| **Komponen** | **Fungsi**                          |
| ------------ | ----------------------------------- |
| Code Editor  | Menulis dan mengedit kode           |
| Browser      | Menjalankan dan menampilkan website |
| File Manager | Mengelola file proyek               |
| Developer    | Memeriksa dan debugging             |
| Validator    | Memeriksa validasi HTML             |
Kita akan menggunakan Visual Studi Code sebagai code editor dan browser seperti Chrome atau Firefox untuk melihat hasilnya.

---
## 2.2 Text Editor dan Code Editor
Text editor merupakan aplikasi untuk membuat dan mengedit teks biasa.
==🔵**Contohnya :** Notepad, Vim, dan Nano.==

Sementara itu, code editor mempunyai fitur tambahan untuk membantu proses pengembangan lunak.

| **Fitur**           | **Text Editor Dasar** | **Code Editor**  |
| ------------------- | --------------------- | ---------------- |
| Menulis teks        | Ya                    | Ya               |
| Syntax Highlighting | Terbatas              | Ya               |
| Auto Completion     | Terbatas              | Ya               |
| Extensions          | Terbatas              | Ya               |
| Integrated Terminal | Umumnya tidak         | Umumnya tersedia |
| Code Formatting     | Terbatas              | Ya               |
HTML sebenarnya dapat ditulis menggunakan text editor sederhana. Namun, code editor akan mempermudah proses pembelajaran dan pengembangan.

---
## 2.3 Mengenal Visual Studi Code

| ![[Pasted image 20261222160457.png\|236]] | **Visual Studi Code**<br>==🔴Code editor - Microsoft==<br><br>VS Code merupakan code editor yang mendukung berbagai bahasa pemrograman dan markup, termasuk HTML, CSS, JavaScript, Python, dan C++. |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

**Bagian utama VS Code**
![[Pasted image 20261222160757.png]]

| **Bagian**      | **Fungsi**                   |
| --------------- | ---------------------------- |
| Activity Bar    | Navigasi fitur utama         |
| Explorer        | Mnegelola file dan folder    |
| Editor          | Tempat menulis kode          |
| Terminal        | Menjalankan perintah         |
| Status Bar      | Menampilkan informasi editor |
| Command Palette | Menjalankan perintah         |
| Extensions      | Menambahkan fitur            |
**==🟡Shorcut Penting==**

| **Shorcut**      | **Fungsi**      |
| ---------------- | --------------- |
| Ctrl + Shift + P | Command Palette |
| Ctrl + S         | Save            |
| Ctrl + N         | New File        |
| Ctrl + O         | Open File       |
| Ctrl + /         | Toggle Comment  |
| Ctrl + Shift + E | Explorer        |
| Alt + Shift + F  | Format Document |
| Ctrl +           | Terminal        |

---
## 2.4 Instalasi dan Konfigurasi VS Code
Tahapan instalasi:
1. Buka website resmi Visual Studi Code.
2. Pilih installer sesuai sistem operasi.
3. Unduh installer.
4. Jalankan installer.
5. Ikuti instruksi instalasi.
6. Buka VS Code.

**==🟢Konfigurasi Dasar==**

| **Pnegaturan** | Rekomendasi       |
| -------------- | ----------------- |
| Font Size      | 14 - 16           |
| Tab Size       | 4                 |
| Word Wrap      | On                |
| Auto Save      | Opsional          |
| Format on Save | On                |
| Color Theme    | Sesuai preferensi |


**==🔴Extensions yang Direkomendasikan==**

| **Extensions**   | Kegunaan                             |
| ---------------- | ------------------------------------ |
| Live Server      | Menjalankan local development server |
| Prettier         | Memformat kode                       |
| Auto Rename Tag  | Membantu mengubah pasangan tag       |
| HTML CSS Support | Membantu autocomplete HTML dan CSS   |
>[!note] Catatan
>Extensions bersifat opsional. Untuk mulai belajar HTML, kita tidak harus memasang semuanya.

---
## 2.5 Struktur Folder Proyek
Dalam pengembangan website, file sebaiknya disusun secara terorganisir.

Misalnya kita membuat proyek bernama ```belajar-html```.

**==🔴Struktur foldernya :==**
```
belajar-html/
|
+-- index.html
|
+-- pages/
|   +-- about.html
|   +-- contact.html
|
+-- assets/
|   +-- images/
|   |   +-- logo.png
|   |   +-- profile.jpg
|   |
|   +-- audio/
|   +-- video/
|
+-- css/
|   +-- style.css
|
+-- js/
    +-- script.js
```

**==🔵Fungsi setiap bagian :==**

| **File atau Folder** | **Kegunaan**     |
| -------------------- | ---------------- |
| ```index.html```     | Halaman utama    |
| ```pages/```         | Halaman tambahan |
| ```assets/```        | Resource proyek  |
| ```images/```        | File gambar      |
| ```audio/```         | File audio       |
| ```video/```         | File video       |
| ```css/```           | Stylesheet       |
| ```js/```            | JavaScript       |
>[!note] Mengapa struktur folder penting ?
>Struktur folder yang baik mempermudah pencarian file, mengurangi kesalahan path, dan emmudahkan maintenance ketika proyek semakin besar.

---
## 2.6 Mengenal *File Path*
*Path* merupakan alamat yang digunakan untuk menemukan suatu file.
Dalam HTML, terdapat dua bentuk yang sering digunakan.

### A. *Relative Path*
*Relative path* merupakan alamat file berdasarkan lokasi dokumen saat ini.
```html
<img src="assets/images/logo.png" alt="Logo">
```
Jika file HTML berada di folder utama proyek, browser akan mencar gambar dalam folder ```assets/images```.

**==🔵Contoh lain :==**
```html
<img
    src="https://example.com/images/logo.png"
    alt="Contoh gambar"
>
```

### B. *Absolute URL*
*Absolute URL* merupakan alamat lengkap menuju suatu source.
```html
<img
    src="https://example.com/images/logo.png"
    alt="Contoh gambar"
>
```

**==🟣Perbandingan==**

| ***Relative Path***                 | **Absolute URL***                          |
| ----------------------------------- | ------------------------------------------ |
| Berdasarkan lokasi dokumen          | Menggunakan alamat lengkap                 |
| Umumnya digunakan untuk file proyek | Umumnya digunakan untuk resource eksternal |
| Contoh ```images/logo.png```        | Contoh ```https://example.com/logo.png```  |

---
## 2.7 Membuat File HTML Pertama
Sekarang kita mulai praktik.
Buat folder bernama :
```
belajar.html/
```
Kemudian buka folder tersebut menggunakan VS Code.
Buat file :
```
index.html
```
Masukkan kode berikut :
```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Website Pertamaku</title>
</head>
<body>

    <h1>Hello World!</h1>

    <p>
        Ini adalah website pertama saya
        menggunakan HTML.
    </p>

</body>
</html>
```
Simpan file menggunakan ```Ctrl + s```.

---
## 2.8 Menjalankan HTML di Browser.
Ada dua metode utama untuk menjalankan dokumen HTML sederhana.
**==🟢Metode 1 - Membuka File Langsung==**
1. Buka folder proyek.
2. Cari ```index.html```.
3. Klik dua kali file tersebut.
4. Browser akan membuka halaman.

Browser akan menggunakan alamat lokal dengan skema `file://`.

**==🟠Metode 2 - Menggunakan Live Server==**
1. Buka proyek melalui VS Code.
2. Pasang extensions `Live Server`.
3. Klik kanan `index.html`.
4. Pilih `Open with Live Server`.

Browser akan membuka alamat lokal seperti ini :
```
https://127.0.0.1:5500/
```

**==🔴Perbandingan==**

| **Aspek**          | **File Langsung** | **Live Server**                     |
| ------------------ | ----------------- | ----------------------------------- |
| Menggunakan server | Tidak             | Ya                                  |
| Alamat             | `file://`         | `https://localhost`                 |
| Auto Reload        | Tidak otomatis    | Ya                                  |
| Cocok untuk        | HTML Sederhana    | Development                         |
| Internet           | Tidak diperlukan  | Tidak diperlukan untuk proyek lokal |

---
## 2.9 *Browser Developer Tools*
*Developer Tools* merupakan sekumpulan alat bawaan browser yang digunakan untuk memeriksa dan menganalisis website.
**==🔵Cara membukanya :==**
- Tekan `F12`.
- Tekan `Ctrl + Shift + I`.
- Klik kanan halaman lalu pilih `Inspect`.
![[Pasted image 20261223125009.png]]**==🟡Panel Utama==**

| **Panel**   | **Fungsi**                               |
| ----------- | ---------------------------------------- |
| Elements    | Memeriksa struktur DOM dan CSS           |
| Console     | Melihat pesan dan menjalankan JavaScript |
| Source      | Memeriksa source code                    |
| Network     | Memeriksa request dan resource           |
| Application | Memeriksa storage dan aplikasi web       |
| Performance | Menganalisis performa                    |
Sebagai contoh, ketika kamu membuka panel Elements, kamu dapat melihat struktur HTML, yang sedang diproses browser.
Kamu juga dapat mengubah teks atau atribut elemen secara langsung untuk eksperimen.
Perlu diingat bahwa perubahan sementara di DevTools tidak otomatis mengubah file HTML asli di VS Code.

---
## 2.10 HTML Validator dan Dokumentasi
Dalam pengembangan web, kode tidak cukup hanya bisa ditampilkan. Kita juga perlu memastikan dokumen sesuai dengan standar HTML.
**==🟢HTML Validator==**
Validator merupakan alat untuk memeriksa validitas dokumen HTML.
Salah satu alat yang dapat digunakan adalah `W3C Markup Validation Service`.
Validator membantu menemukan kesalahan seperti :
- Kesalahan struktur.
- Kesalahan nesting.
- Atribut yang tidak sesuai.
- Penggunaan elemen yang tidak valid.

**==🟡Dokumentasi Referensi==**

| **Sumber**      | **Kegunaan**         |
| --------------- | -------------------- |
| `MDN Web Docs`  | Panduan HTML         |
| `WHATWG`        | Spesifikasi HTML     |
| `Can I Use`     | Kompabilitas browser |
| `W3C Validator` | Validasi dokumen     |

---
# BAB 3 - STRUKTUR DASAR DOKUMEN HTML
---
## 3.1 Anatomi Struktur Dokumen HTML
Dokumen HTML memiliki struktur hirarkis yang digunakan browser untuk memahami isi dan susunan sebuah halaman web.
struktur ini terdiri dari beberapa bagian utama :
- DOCTYPE : deklarasi tipe dokumen.
- HTML : elemen akar dokumen.
- head : bagian metadata dokumen.
- BODY : bagian konten utama halaman.

**==🔴Contoh dokumen HTML==**
```html
<!DOCTYPE html>
<html lang="id">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Belajar HTML</title>
</head>

<body>

    <h1>Selamat Datang</h1>

    <p>
        Ini adalah halaman HTML pertama saya.
    </p>

</body>

</html>
```

**==🟢Visualisasi Struktur Dokumen==**
```
HTML DOCUMENT
│
├── DOCTYPE
│
└── HTML
    │
    ├── HEAD
    │   │
    │   ├── META CHARSET
    │   ├── META VIEWPORT
    │   └── TITLE
    │
    └── BODY
        │
        ├── H1
        │
        └── P
```

**==🔵Penjelasan Setiap Bagian==**
1. **DOCTYPE**
   Deklarasi yang memberitahukan browser bahwa dokumen menggunakan standar HTML modern.
2. **HTML**
   Elemen akar yang menjadi induk dari seluruh elemen utama dokumen.
3. **HEAD**
   Bagian yang menyimpan metadata, judul konten, dan referensi resource pendukung.
4. **BODY**
   Bagian yang menampung konten utama halaman web.
Perlu dipahami bawah struktur tersebut merupakan susunan konseptual. Dalam HTML, beberapa elemen dapat dihilangkan secara opsional dalam kondisi tertentu, tetapi untuk pembelajaran pengembangan profesional, sebaiknya kita menulis struktur secara eksplisit.
---
## 3.2 Deklarasi DOCTYPE
DOCTYPE merupakan singkatan dari *Document Type Declaration*.
DOCTYPE adalah deklarasi yang ditempatkan pada awal dokumen HTML untuk memberi tahu browser mengenai jenis dokumen yang sedang diproses.

Dalam HTML modern, deklarasi yang digunakan adalah :
```html
<!DOCTYPE html>
```
Deklarasi tersebut harus ditempatkan sebelum elemen `<html>`.

**==🟢Contoh==**
```html
<!DOCTYPE html>
<html lang="id">
<head>
    <title>Website Saya</title>
</head>
<body>
    <h1>Hello World</h1>
</body>
</html>
```

**Mengapa DOCTYPE Penting ?**
Browser memiliki beberapa mode pemrosesan dokumen yang berkaitan dengan kompabilitas terhadap website lama.
Tiga mode yang perlu diketahui :
1. **Standards Mode**
   Browser memproses dokumen menggunakan perilaku standar web modern.
2. 