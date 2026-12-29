# SolarWell Twin — Off-Grid Solar Microgrid & Wellhead Telemetry Simulator

Aplikasi web *engineering digital twin* bergaya **SCADA / Industrial Telemetry** yang mensimulasikan sistem pemantauan sumur migas (*wellhead telemetry*) *off-grid* bertenaga panel surya (*DC Microgrid*) dan rangkaian **DC-DC Buck Converter** secara *real-time*.

## Fitur Utama

- **Modul 1 — DC Microgrid & DC-DC Buck Converter Designer:**
  - Pengaturan kapasitas PV (`50–500 Wp`), intensitas matahari (`0–100%`) atau mode otomatis siklus harian (*Auto Diurnal Cycle*), tegangan bus baterai (`12 V` / `24 V`), dan kapasitas baterai (`20–200 Ah`).
  - Kalkulator *Buck Converter* real-time: $D = \frac{V_{out}}{V_{in}} \times 100\%$, estimasi efisiensi $\eta \in [88\%, 92\%]$, daya beban $P_{out} = V_{out} \times I_{load}$, daya input baterai $P_{in\_buck} = P_{out} / \eta$, dan disipasi daya $P_{loss}$.
  - *Emergency TX Burst*: saat status `CRITICAL` aktif, arus beban transmisi telemetri otomatis melonjak (`+2.5 A`) dan mempercepat pengurasan baterai.
- **Modul 2 — Live Wellhead Telemetry & Fault Injection:**
  - Grafik osiloskop *real-time* (pembaruan `1 Hz`, *sliding window* 60 titik terakhir, `isAnimationActive={false}`) untuk **Wellhead Pressure** (`PSI` & konversi otomatis `Bar`, $1\text{ bar} = 14.5038\text{ PSI}$) dan **Wellhead Temperature** (`°C`) lengkap dengan garis ambang batas *Warning* dan *Critical*.
  - Kontrol *Fault Injection*: **Inject Pressure Spike**, **Inject Thermal Drift**, **Simulate Cloud / Power Drop**, dan **Reset System**.
  - **Event-Driven Alert Log** dengan filter tingkat keparahan (`All`, `Warning`, `Critical`), tombol **Acknowledge** per baris, dan **Ack All**.
- **Modul 3 — Energy Balance, Statistik & Ekspor CSV:**
  - Indikator **Battery State of Charge (SoC)** visual dengan status `CHARGING` / `DISCHARGING` / `FLOAT`, peringatan `LOW BATTERY WARNING` (`< 20%`), dan grafik keseimbangan daya $P_{in}$ vs. $P_{out}$.
  - Kontrol **Pause / Resume** simulasi dan **Export CSV** untuk mengunduh hingga 500 baris riwayat telemetri dalam format `.csv` siap pakai di Excel atau Python.

## Cara Menjalankan

### Opsi 1: Mode Pengembangan (React + Vite + Tailwind CSS + Recharts)
Pastikan [Node.js](https://nodejs.org/) (v18+) terpasang, lalu jalankan:
```bash
npm install
npm run dev
```

Untuk menjalankan unit test *physics simulation engine*:
```bash
npm test
```

Untuk *production build*:
```bash
npm run build
```

### Opsi 2: Pratinjau Langsung Tanpa Node.js
Buka file `preview.html` langsung di browser (Chrome/Edge/Firefox) atau jalankan server lokal ringan dengan Python:
```bash
python -m http.server 8080
```
lalu buka `http://localhost:8080/preview.html`.
