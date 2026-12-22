# Calendar

Kalender Google tampil di sini memakai salinan lokal. Obsidian mengambil ulang feed saat Vault terbuka dan terhubung ke internet; file cache terakhir tetap dapat dibaca saat offline.

```fc-calendar
view: dayGridMonth
height: 700px
calendars: Google Calendar Offline Cache
```

## Sumber kalender

File cache: [[Calendar/Google Calendar.ics]]

Sinkronisasi berjalan tiap 5 menit selama Obsidian terbuka. Ini pembaruan berkala, bukan perubahan instan. Google Calendar hanya dibaca; Obsidian tidak mengubah acara Google.

## Langkah pertama

1. Buka **Settings → Community plugins → Browse** dan pasang **Full Calendar Remastered**.
2. Di pengaturan Full Calendar, tambahkan sumber **ICS (Local)** dengan file `Database/Calendar/Google Calendar.ics`, lalu beri nama `Google Calendar Offline Cache`.
3. Buka **Settings → Google Calendar Offline Cache**.
4. Dari Google Calendar di komputer, buka **Settings → Settings for my calendars → [kalendermu] → Integrate calendar → Secret address in iCal format**.
5. Di pengaturan plugin Obsidian, buat Secret baru di **Obsidian Keychain**, tempel alamat rahasia tadi langsung ke sana, lalu pilih Secret itu. Jangan kirim alamatnya lewat chat atau menaruhnya di catatan.
6. Jalankan **Sync now**. Setelah berhasil, acara tersimpan di file cache di atas dan bisa dibaca offline.

Kalau kamu punya beberapa kalender Google, masing-masing punya alamat iCal sendiri dan perlu sumber cache tersendiri.
