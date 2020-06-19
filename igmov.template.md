Kumpulan _class_ template untuk membuat video instagram dan video youtube.

Terdapat dua template yang bisa kamu gunakan.

- [Intagram](#Instagram) - Video berukuan `400px` x `400px`
- [Youtube](#Youtube) - Video berukuran `1080px` x `600px`

---

## Instagram

`igmov.template.ig` berisi class dengan nama `template*`
dengan tanda `*` merupakan nomer dari template yang ada.
Semua tample memiliki _method_ dan _properti_ yang sama.

### igmov.template.ig.template\*()

Class untuk membuat video instagram berukuran `400px` x `400px`

#### setBg(path)

Menggunakan gambar latar belakang dari file dalam komputer.

> **paramter**:
>
> - **path** - _string_, lokasi file gambar disimpan

#### setTitle(text)

Mengatur judul dari podcast.

> **Paremeter**:
>
> - **text** - _string_, judul podcast.

#### setLogo(path)

Menggunakan gambar logo dari file dalam komputer.

> **Paramter**:
>
> - **path** - _string_, lokasi gambar disimpan.

#### showSpotify()

Menampilkan tulisan _listen on Spotify_ pada video.

#### useNgupukLogo()

Menggunakan logo ngupuk sebagai logo dalam video.

#### useRandomBg(keyword)

Menggunakan gambar latar belakang secara random.

> **Parameter**:
>
> - **keyword** - _string_, kata kunci dari gambar latar belakang.

#### show()

Menampilkan gambar video pada _frame_ pertama.

> **Return**:
>
> - **img** - _PIL.Image_, gambar pada frame pertama.

#### makeVideo(audioPath, resultPath)

Melakukan render video dengan audio dari komputer.

> **Parameter**:
>
> - **audioPath** - _string_, lokasi file audio.
> - **resultPath** - _string_, lokasi file video akan disimpan.

## Youtube

Dalam pengembangan...
