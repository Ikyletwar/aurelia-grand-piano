# 🎹 AURELIA — Grand Piano Web Interaktif / Interactive Web Grand Piano

<p align="center">
  <img src="docs/demo.gif" alt="Demo AURELIA — piano interaktif 88 tuts" width="820">
</p>

<p align="center">
  <a href="https://ikyletwar.github.io/aurelia-grand-piano/"><b>▶ Live Demo (GitHub Pages)</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Ikyletwar/aurelia-grand-piano">Source Code</a>
</p>

> **Satu file `index.html`, tanpa build tools, tanpa backend, 100% library & aset dari CDN gratis.**
> One `index.html` file, no build tools, no backend, 100% free CDN libraries and assets.

---

## 🇮🇩 Bahasa Indonesia

### Deskripsi

**AURELIA** adalah piano interaktif 88 tuts (A0–C8) ultra-realistis yang berjalan sepenuhnya di browser. Tampilannya bergaya *classic grand piano*: bodi kayu hitam mengilap (glossy ebony), aksen garis emas tipis, kain felt merah tua, tuts putih gading, dan tuts hitam matte dengan animasi tekan 3D. Suara piano memakai sampel **Salamander Grand Piano** melalui Tone.js, ditambah flute, trumpet, dan saxophone dari WebAudioFont.

### Fitur utama

- **88 tuts penuh A0–C8** — 52 tuts putih + 36 tuts hitam, responsif untuk mouse, slide, dan multi-touch (tanpa zoom/scroll browser).
- **Minimap 88 tuts** — kotak viewport aktif dapat diklik/di-drag untuk menggeser oktaf secara mulus di HP maupun desktop.
- **Mapping QWERTY Q = C (do)** — default blok putih **C4–G7**: `Q=C4, W=D4, E=E4, R=F4, T=G4, Y=A4, U=B4, I=C5, … M=G7`. `Shift + huruf` = sharp (+1 semitone, kecuali E/B). Tombol `−`/`+` atau `-`/`=` menggeser oktaf; blok level C1–C5 tersedia. Badge nama not dan huruf shortcut bisa ditampilkan/disembunyikan.
- **Mesin audio modular** — `Tone.Sampler` Salamander Grand Piano (30 sampel, pitch-shifting otomatis) → Master Gain → Hall Reverb → Limiter → Analyser → MediaStreamDestination + output. Indikator loading sampel dan retry otomatis saat gagal.
- **Multi-instrumen** — Grand Piano, Flute (GM 73), Trumpet (GM 56), Saxophone (GM 65) via WebAudioFontPlayer dengan pemuatan dinamis, cache, dan saklar instan.
- **Kontrol ekspresi** — Sustain Pedal (tombol toggle + tahan `Spacebar`), Master Volume, Hall Reverb (wet/dry), Velocity Sensitivity (Soft/Medium/Hard/Dynamic berdasarkan posisi vertikal sentuhan), Transpose (−12 hingga +12 semitone), dan toggle Key Labels.
- **OLED Display** — Real-time Chord Detector (mis. C Major, Am7, Fmaj7, G7sus4, D#dim) + daftar not aktif, serta Audio Visualizer gelap-emas (waveform/bars) dari `AnalyserNode`.
- **Scale Highlighter** — Root C–B dan Scale Off/Major/Natural Minor/Harmonic Minor/Major Pentatonic/Blues; menandai tuts dengan titik/garis emas halus.
- **Metronom** — Start/Stop, BPM 40–240, Tap Tempo, birama 4/4, 3/4, 6/8, suara klik dengan aksen ketukan pertama, dan indikator visual.
- **Web MIDI API** — Deteksi otomatis perangkat MIDI USB/Bluetooth, daftar nama perangkat, dukungan Note On (velocity asli), Note Off, dan CC 64 (sustain pedal fisik), termasuk hot-plug.
- **Dual Recorder** — Tombol Record/Stop merekam sekaligus: (1) audio internal via `MediaRecorder` dari `MediaStreamDestination`, dan (2) not/velocity/sustain ke objek `Midi` dari `@tonejs/midi`. Hasilnya menampilkan preview audio + tombol **Download Audio** dan **Download MIDI (.mid)**.
- **Import & Putar MIDI** — Tombol `Load MIDI (.mid)` memuat file MIDI pengguna, dengan kontrol Play, Pause, Stop, progress bar + waktu, dan animasi tuts menyala otomatis mengikuti lagu.
- **Responsif** — Tata letak rapi di desktop dan HP, tema ebony–emas–merah felt konsisten.

### Mulai cepat

1. **Online:** buka [https://ikyletwar.github.io/aurelia-grand-piano/](https://ikyletwar.github.io/aurelia-grand-piano/) (disarankan Chrome/Edge desktop terbaru).
2. **Lokal:** unduh `index.html`, lalu buka langsung di browser atau jalankan server statis sederhana:
   ```bash
   python3 -m http.server 8080
   # buka http://localhost:8080
   ```
3. Klik/tap halaman sekali agar audio aktif dan tunggu indikator loading sampel selesai.
4. Mainkan dengan keyboard, mouse, sentuhan, atau perangkat MIDI eksternal.

### Kontrol

| Aksi | Cara |
|---|---|
| Tut putih (C4–G7) | `Q W E R T Y U I O P A S D F G H J K L Z X C V B N M` — `Q` = C4 (do) |
| Tut hitam (sharp) | `Shift + huruf` (mis. `Shift+Q` = C♯4; `Shift+E`/`Shift+B` diabaikan karena E/B tidak punya sharp di atasnya) |
| Geser oktaf | Tombol `−` / `+` di panel, atau tombol keyboard `-` / `=` |
| Sustain pedal | Tombol **Sustain (Space)**, tahan `Spacebar`, atau CC 64 dari MIDI hardware |
| Mouse / sentuh | Klik tuts; di layar sentuh tahan beberapa tuts sekaligus (multi-touch) |
| Menggeser keyboard | Drag atau klik **minimap** di atas keyboard |
| Instrumen | Tombol Grand Piano / Flute / Trumpet / Saxophone |
| Rekaman | Card **Recorder** → `Record` → mainkan piano → `Stop` → preview + Download Audio / Download MIDI |
| Putar MIDI | Card **MIDI Player** → `Load MIDI (.mid)` → `Play` / `Pause` / `Stop` |

**Catatan browser:** Web MIDI API dan MediaRecorder bergantung browser (Chrome/Edge desktop paling lengkap; Firefox mungkin menampilkan MIDI "tidak didukung"). Piano inti, multi-touch, dan tombol QWERTY tetap berfungsi di browser modern. Koneksi internet diperlukan untuk CDN dan sampel suara.

### Tangkapan layar

| Desktop (1440px) | Mobile (390px) |
|---|---|
| ![Desktop](docs/screenshots/desktop.png) | ![Mobile](docs/screenshots/mobile.png) |

*Tangkapan layar diambil dengan Firefox headless, sehingga panel MIDI menampilkan "Tidak didukung"; di Chrome/Edge desktop panel tersebut menampilkan perangkat MIDI yang terhubung. Audio distub saat pengambilan gambar agar chord detector, scale highlighter, keyboard, dan visualizer terlihat tanpa overlay pemuatan sampel.*

### Teknologi & CDN

| Komponen | URL |
|---|---|
| Tailwind CSS | https://cdn.tailwindcss.com |
| Tone.js v14.8.49 | https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js |
| Sampel Salamander Grand Piano | https://tonejs.github.io/audio/salamander/ |
| WebAudioFont Player | https://surikov.github.io/webaudiofont/npm/dist/WebAudioFontPlayer.js |
| Preset Flute (GM 73) | https://surikov.github.io/webaudiofontdata/sound/0730_Aspirin_sf2_file.js |
| Preset Trumpet (GM 56) | https://surikov.github.io/webaudiofontdata/sound/0560_Aspirin_sf2_file.js |
| Preset Saxophone (GM 65) | https://surikov.github.io/webaudiofontdata/sound/0650_Aspirin_sf2_file.js |
| @tonejs/midi 2.0.28 | https://cdn.jsdelivr.net/npm/@tonejs/midi@2.0.28/build/Midi.js |

Tanpa langkah build: seluruh HTML/CSS/JS aplikasi ada di dalam satu file `index.html`.

### Pengujian

- **QA otomatis (Firefox headless):** regresi Fase 1–3 **95/95 assertion** dan Fase 4 **100/100 assertion** — **0 FAIL, 0 page error**. Cakupan Fase 4: mapping Q=C4, Web MIDI UI (perangkat mock: tampil nama, Note On + velocity, Note Off, CC 64, hot-plug), dual recorder (preview audio + file `.mid` diparse ulang berisi not, velocity, durasi, CC 64), MIDI player (impor `.mid`, Play/Pause/Stop, progress, tuts menyala otomatis), serta regresi chord detector, visualizer, scale highlighter, dan metronom.
- **Smoke audio nyata:** Tone.js + sampel Salamander + WebAudioFont (flute) mencapai state `ready` setelah retry otomatis. Di Firefox headless, unduhan sampel dari CDN sempat gagal CORS sementara lalu pulih pada interaksi berikutnya.
- **Uji manual yang disarankan:** MediaRecorder asli (`.webm`/`.m4a`), izin & perangkat Web MIDI fisik, variasi file `.mid` pengguna, gestur unlock audio, serta sentuhan/scroll di perangkat mobile nyata.
- `index.html` dirakit byte-for-byte dari sumber di folder `parts/` saat pengembangan; versi di repo ini adalah file tunggal siap pakai.

### Kredit & Lisensi Aset

- **Piano samples:** Salamander Grand Piano by **Alexander Holm**, berlisensi **CC BY 3.0** — https://creativecommons.org/licenses/by/3.0/ — sumber sampel: https://tonejs.github.io/audio/salamander/
- **Tone.js** (Tone.js — MIT) — https://tonejs.github.io/
- **WebAudioFont** — https://github.com/surikov/webaudiofont
- **@tonejs/midi** — https://github.com/Tonejs/Midi
- **Tailwind CSS** — https://tailwindcss.com/

Kredit sampel piano juga tercantum di footer aplikasi: *Piano samples: Salamander Grand Piano by Alexander Holm (CC BY 3.0)*.

---

## 🇬🇧 English

### Overview

**AURELIA** is an ultra-realistic, fully browser-based 88-key (A0–C8) interactive grand piano. It features a classic grand piano look: glossy ebony body, thin gold accents, deep red felt, ivory-white keys, and matte black keys with realistic 3D press animation. The piano sound uses **Salamander Grand Piano** samples through Tone.js, plus flute, trumpet, and saxophone powered by WebAudioFont.

### Highlights

- **Full 88-key keyboard A0–C8** — 52 white + 36 black keys with mouse, drag, and multi-touch support (no browser zoom/scroll while playing).
- **Interactive minimap** — shows the active viewport; click or drag to smoothly move octaves on both mobile and desktop.
- **QWERTY mapping Q = C (do)** — default white-key block **C4–G7**: `Q=C4, W=D4, E=E4, R=F4, T=G4, Y=A4, U=B4, I=C5, … M=G7`. `Shift + letter` plays a sharp (+1 semitone; E/B have no sharp above). Use `−`/`+` buttons or `-`/`=` keys to shift octaves (C1–C5 blocks). Key labels can be toggled.
- **Modular audio engine** — `Tone.Sampler` Salamander Grand Piano (30 samples with automatic pitch-shifting) → Master Gain → Hall Reverb → Limiter → Analyser → MediaStreamDestination + output. Includes a sample loading indicator and automatic retry on failure.
- **Multiple instruments** — Grand Piano, Flute (GM 73), Trumpet (GM 56), Saxophone (GM 65) via WebAudioFontPlayer with dynamic loading, caching, and instant switching.
- **Expression controls** — Sustain Pedal (toggle button + hold `Spacebar`), Master Volume, Hall Reverb wet/dry, Velocity Sensitivity (Soft/Medium/Hard/Dynamic based on vertical touch position), Transpose (−12 to +12 semitones), and a Key Labels toggle.
- **OLED display** — Real-time Chord Detector (e.g. C Major, Am7, Fmaj7, G7sus4, D#dim) with active note list, plus a live gold-toned Audio Visualizer (waveform/bars) fed by the `AnalyserNode`.
- **Scale Highlighter** — Root C–B and Scale Off/Major/Natural Minor/Harmonic Minor/Major Pentatonic/Blues; highlights keys with subtle gold markers.
- **Metronome** — Start/Stop, 40–240 BPM slider, Tap Tempo, 4/4, 3/4, and 6/8 time signatures, sharp click with an accented first beat, and beat indicators.
- **Web MIDI API** — Automatically detects USB/Bluetooth MIDI devices, lists device names, supports Note On (real velocity), Note Off, and CC 64 (hardware sustain pedal), including hot-plug.
- **Dual Recorder** — Record/Stop simultaneously captures: (1) internal audio via `MediaRecorder` from the `MediaStreamDestination`, and (2) notes/velocity/sustain into a `Midi` object from `@tonejs/midi`. After stopping, an audio preview plus **Download Audio** and **Download MIDI (.mid)** buttons appear.
- **MIDI Import & Playback** — `Load MIDI (.mid)` loads user MIDI files with Play, Pause, Stop, a progress bar/time display, and automatic key animations following the song.
- **Responsive** — Clean ebony–gold–felt layout on desktop and mobile.

### Quick start

1. **Online:** open [https://ikyletwar.github.io/aurelia-grand-piano/](https://ikyletwar.github.io/aurelia-grand-piano/) (Chrome/Edge desktop recommended).
2. **Local:** download `index.html` and open it directly in a browser, or serve it:
   ```bash
   python3 -m http.server 8080
   # then open http://localhost:8080
   ```
3. Click/tap the page once to unlock audio, and wait for the sample loading indicator to finish.
4. Play with the keyboard, mouse, touch, or an external MIDI device.

### Controls

| Action | How |
|---|---|
| White keys (C4–G7) | `Q W E R T Y U I O P A S D F G H J K L Z X C V B N M` — `Q` = C4 (do) |
| Black keys (sharps) | `Shift + letter` (e.g. `Shift+Q` = C♯4; `Shift+E`/`Shift+B` are ignored because E/B have no sharp above) |
| Shift octaves | `−` / `+` buttons in the panel, or `-` / `=` keyboard keys |
| Sustain pedal | **Sustain (Space)** button, hold `Spacebar`, or CC 64 from a MIDI controller |
| Mouse / touch | Click keys; on touchscreens hold multiple keys at once (multi-touch) |
| Scroll the keyboard | Drag or click the **minimap** above the keyboard |
| Instrument | Grand Piano / Flute / Trumpet / Saxophone buttons |
| Recording | **Recorder** card → `Record` → play → `Stop` → preview + Download Audio / Download MIDI |
| MIDI playback | **MIDI Player** card → `Load MIDI (.mid)` → `Play` / `Pause` / `Stop` |

**Browser notes:** Web MIDI API and MediaRecorder support varies by browser (desktop Chrome/Edge are the most complete; Firefox may show MIDI as unsupported). Core piano, multi-touch, and QWERTY controls work in modern browsers. An internet connection is required for the CDN assets and piano samples.

### Screenshots

| Desktop (1440px) | Mobile (390px) |
|---|---|
| ![Desktop](docs/screenshots/desktop.png) | ![Mobile](docs/screenshots/mobile.png) |

*Captured with headless Firefox, where Web MIDI is unsupported (the MIDI panel reads "Tidak didukung" / "Unsupported"); on desktop Chrome/Edge the panel lists connected MIDI devices. Audio was stubbed during capture so the chord detector, scale highlighter, keyboard, and visualizer are visible without the sample-loading overlay.*

### Tech stack & CDN

| Component | URL |
|---|---|
| Tailwind CSS | https://cdn.tailwindcss.com |
| Tone.js v14.8.49 | https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js |
| Salamander Grand Piano samples | https://tonejs.github.io/audio/salamander/ |
| WebAudioFont Player | https://surikov.github.io/webaudiofont/npm/dist/WebAudioFontPlayer.js |
| Flute preset (GM 73) | https://surikov.github.io/webaudiofontdata/sound/0730_Aspirin_sf2_file.js |
| Trumpet preset (GM 56) | https://surikov.github.io/webaudiofontdata/sound/0560_Aspirin_sf2_file.js |
| Saxophone preset (GM 65) | https://surikov.github.io/webaudiofontdata/sound/0650_Aspirin_sf2_file.js |
| @tonejs/midi 2.0.28 | https://cdn.jsdelivr.net/npm/@tonejs/midi@2.0.28/build/Midi.js |

No build step: all application HTML/CSS/JS lives inside the single `index.html`.

### Testing

- **Automated QA (headless Firefox):** Phase 1–3 regression **95/95 assertions** and Phase 4 **100/100 assertions** — **0 FAIL, 0 page errors**. Phase 4 coverage: Q=C4 mapping, Web MIDI UI (mock device: name shown, Note On + velocity, Note Off, CC 64, hot-plug), dual recorder (audio preview + `.mid` file re-parsed with notes, velocity, durations, CC 64), MIDI player (`.mid` import, Play/Pause/Stop, progress, automatic key animations), plus chord detector, visualizer, scale highlighter, and metronome regressions.
- **Real audio smoke test:** Tone.js + Salamander samples + WebAudioFont (flute) reached `ready` after an automatic retry. In headless Firefox, CDN sample downloads briefly failed with CORS errors, then recovered on the next interaction.
- **Recommended manual checks:** real MediaRecorder output (`.webm`/`.m4a`), physical Web MIDI permissions/devices, varied user `.mid` files, audio-unlock gestures, and touch/scroll on a real mobile device.
- `index.html` is assembled byte-for-byte from the `parts/` sources during development; the file in this repository is the ready-to-use single-file build.

### Credits & Asset Licenses

- **Piano samples:** Salamander Grand Piano by **Alexander Holm**, licensed under **CC BY 3.0** — https://creativecommons.org/licenses/by/3.0/ — sample source: https://tonejs.github.io/audio/salamander/
- **Tone.js** — MIT — https://tonejs.github.io/
- **WebAudioFont** — https://github.com/surikov/webaudiofont
- **@tonejs/midi** — https://github.com/Tonejs/Midi
- **Tailwind CSS** — https://tailwindcss.com/

The sample attribution also appears in the app footer: *Piano samples: Salamander Grand Piano by Alexander Holm (CC BY 3.0)*.
