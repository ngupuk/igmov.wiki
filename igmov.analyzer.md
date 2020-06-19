Modul berisi kumpulan fungsi untuk melakukan analisis dalam
dalam proses pembuatan video

## igmov.analyzer.getAudio(path)

Fungsi untuk mengambil data-data yang diperlukan dari file audio.

**Parameter**:

- **path** - _string_, lokasi file.

**Return**:

- **sound** - _1D Array_, array `numpy` data cuplikan suara dari file audio.
- **sr** - _int_, merupakan _sample rate_ (jumlah cuplikan per detik).
- **fps** - _int_, fps video yang biasa dibuat `24`.
- **duration** - _number_, durasi total audio dalam detik.
- **audio** - _Moviepy.AudioClip_, data audio.

## igmov.analyzer.getSound(t, sound, sr=44100, fps=24)

Fungsi untuk mengambil cuplikan suara pada waktu tertentu.
Cuplikan suara merupakan cuplikan pada frame di waktu `t`.

**Parameter**:

- **t** - _number_, waktu cuplikan yang diambil.
- **sound** - _1D array_, data cuplikan suara.
- **sr** - _int_, merupakan _sample rate_ (jumlah cuplikan per detik).
- **fps** - _int_, jumlah frame dalam satu detik video.

**Result**:

- **sound** - _1D array_, data hasil cuplikan suara.

## igmov.analyzer.extract(sound)

Fungsi untuk memisahkan antar kanal kiri (_left_) dan kanal kanan (_right_).

**Parameter**:

- **sound** - _1D array_, data cuplikan suara

**Result**:

- L - _1D array_, data cuplikan suara pada kanal kiri.
- R - _1D array_, data cuplikan suara pada kanal kanan.

## igmov.analyzer.fft(sound, n, res=512)

Melakukan analisis fft dan interpolasi menjadi skala logaritmik.

**Parameter**:

- **sound** - _1D array_, data cuplikan suara.
- **n** - _int_, cacah hasil interpolasi pada skala log.
- **res** - _int_, resolusi fft sebelum interpolasi.

**Return**:

- **spectrumData** - _1D array_, data spektrum hasil analisis.
