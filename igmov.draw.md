Kumpulan fungsi untuk menggambar.

## igmov.draw.fullCircle(pos, image, data)

Fungsi untuk menggambar spektrum suara dengan bentuk lingkaran penuh.

**Parameter**:

- **pos** - (x:_int_, y:_int_, r:_int_), Posisi pusat lingkaran dan jari-jari dari lingkaran yang akan digambar.
- **image** - _PIL.Image_, gambar yang akan ditambahkan spektrum suara.
- **data** - _1D array_, data spektrum suara yang akan dibuat.

**Return**:

- **img** - _PIL.Image_, Gambar setelah ditambah spektrum suara.

## igmov.draw.halfCicrle(pos, image, data)

Fungsi untuk menggambar spektrum suara dengan bentuk setengah lingkaran.

**Parameter**:

- **pos** - (x:_int_, y:_int_, r:_int_), Posisi pusat lingkaran dan jari-jari dari lingkaran yang akan digambar.
- **image** - _PIL.Image_, gambar yang akan ditambahkan spektrum suara.
- **data** - _1D array_, data spektrum suara yang akan dibuat.

**Return**:

- **img** - _PIL.Image_, Gambar setelah ditambah spektrum suara.

## igmov.draw.halfCicrleF(pos, image, data)

Fungsi untuk menggambar spektrum suara dengan bentuk setengah lingkaran degan arah berlawanan dengan `igmov.draw.halfCircle`.

**Parameter**:

- **pos** - (x:_int_, y:_int_, r:_int_), Posisi pusat lingkaran dan jari-jari dari lingkaran yang akan digambar.
- **image** - _PIL.Image_, gambar yang akan ditambahkan spektrum suara.
- **data** - _1D array_, data spektrum suara yang akan dibuat.

**Return**:

- **img** - _PIL.Image_, Gambar setelah ditambah spektrum suara.

## igmov.draw.line(pos, image, data, scale=1, spacing=3, mode='dual)

Fungsi untuk menggambar spektrum suara dengan bentuk garis.

**Parameter**:

- **pos** - (x:_int_, y:_int_), posisi spektrum akan digambar.
- **image** - _PIL.Image_, gambar yang akan ditambahkan spektrum.
- **data** - _1D array_, data spektrum suara yang akan dibuat.
- **scale** - _number_, pengali panjang masing-masing garis yang akan dibuat.
- **spacing** - _int_, jarak antar garis.
- **mode** - _string_ , `"dual"` || `"bottom"` || `"up"`, arah spektrum akan dibuat.

**Return**:

- **img** - _PIL.Image_, Gambar setelah ditambah spektrum suara.

## igmov.draw.lineSpectrum(pos, image, data, width, scale=1, spacing=3, mode="dual")

Fungsi untuk menggambar spektrum suara dengan bentuk garis.

**Parameter**:

- **pos** - (x:_int_, y:_int_), posisi spektrum akan digambar.
- **image** - _PIL.Image_, gambar yang akan ditambahkan spektrum.
- **data** - _1D array_, data spektrum suara yang akan dibuat.
- **width** - _int_, lebar spektrum yang akan dibuat.
- **scale** - _number_, pengali panjang masing-masing garis yang akan dibuat.
- **spacing** - _int_, jarak antar garis.
- **mode** - _string_ , `"dual"` || `"bottom"` || `"up"`, arah spektrum akan dibuat.

**Return**:

- **img** - _PIL.Image_, Gambar setelah ditambah spektrum suara.

## igmov.draw.blackMask(image, alpha=.5)

Fungsi untuk menambahkan efek gelap pada gambar.

**Parameter**:

- **image** - _PIL.Image_, gambar sumber yang akan ditambah efek.
- **alpha** - _float_, tingkat efek gelap dengan nilai `0` sampai `1`.

**Return**:

- **img** - _PIL.Image_, Gambar setelah ditambah efek.
