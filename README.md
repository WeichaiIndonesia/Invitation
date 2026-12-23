# Weichai Indonesia – Invitation Generator

Live: https://weichaiindonesia.github.io/Invitation/
Admin (design editor): https://weichaiindonesia.github.io/Invitation/?admin
Open a specific event: `?event=<folder-name>`, e.g. `?event=2026-12-customer-day`

## Folders

```
index.html                 the generator (one file)
fonts/                     Geologica + HarmonyOS Sans SC (loaded only when needed)
events/index.json          list of events shown in the dropdown (newest first)
events/<id>/template.jpg   the design (any size; default 9:16 portrait)
events/<id>/template.json  where the text fields / QR go, colours, font, WhatsApp messages
events/<id>/guests.csv     guest list for "Pick from guest list" (first line = field ids)
```

## New event (no coding)

1. Open the generator with `?admin` and choose **New event**.
2. **Load design image…**. Then drag the boxes on the preview to where the names go, and set the style, font and size in the Admin panel.
3. Fill in the event name, the date text, the WhatsApp messages and the guest list.
4. Download **template.json**, **guests.csv**, **events/index.json** and the design image.
5. On GitHub, create the folder `events/<id>/`, then upload the image, template.json and guests.csv into it. Replace `events/index.json`.
6. After about 1 minute, reload the page. The new event appears first in the dropdown, and old events stay available.

---

## Acara baru (tanpa ngoding)

1. Buka generator dengan `?admin`, lalu pilih **New event**.
2. **Load design image…**. Tarik kotak di preview ke posisi nama, lalu atur gaya, font, dan ukuran di panel Admin.
3. Isi nama acara, teks tanggal, pesan WhatsApp, dan daftar tamu.
4. Download **template.json**, **guests.csv**, **events/index.json**, dan gambar desain.
5. Di GitHub, buat folder `events/<id>/`, lalu upload gambar, template.json, dan guests.csv ke folder itu. Ganti `events/index.json`.
6. Tunggu sekitar 1 menit, lalu reload. Acara baru muncul paling atas, dan acara lama tetap bisa dipilih.
