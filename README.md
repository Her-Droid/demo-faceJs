# AliFace — Keamanan Parkir Berbasis Pengenalan Wajah

Demo prototipe sistem keamanan parkir kampus (USU) yang **memasangkan wajah pengendara dengan kendaraannya**.

- **Gerbang Masuk:** rekam wajah + plat/jenis kendaraan → simpan pasangan wajah↔motor.
- **Gerbang Keluar:** scan wajah → cocokkan identitas → verifikasi plat. Cocok = izinkan, beda = **alarm**.
- **Dashboard:** metrik, daftar kendaraan di dalam, dan log aktivitas.

## Teknologi
- Single-file HTML/CSS/JS, tanpa build step.
- Face recognition di browser via [`@vladmandic/face-api`](https://github.com/vladmandic/face-api) (TinyFaceDetector + FaceLandmark68 + FaceRecognitionNet).
- Data pasangan disimpan di `localStorage` (demo — tidak dikirim ke server, privasi terjaga).

## Menjalankan
```bash
python3 -m http.server 8777
# buka http://localhost:8777/index.html
```
Butuh koneksi internet (memuat library & model dari CDN) dan izin kamera.

Domain: **aliface.acadeva.id**
