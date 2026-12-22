# Pars 🐾

Telefonda ve bilgisayarda tarayıcıda açılan 3 boyutlu sanal kedi oyunu. Pars, açık gri-mavi gözlü, uzun ve kabarık tüylü bembeyaz bir kedi.

## Neler yapabilirsin

- 🍗 **Mama:** Kafasını kaseye sokup çıtır çıtır yer. Tokken koklar ama yemez.
- 💧 **Su:** Diliyle şapırdatarak içer. Susamamışsa içmez.
- 🐟 **Ödül:** Ödül mamasını kapar.
- 🪶 **Oyna:** Tüyü parmağınla sallarsın. Pars zıplar, pusuya yatıp üstüne atılır, pati atar.
- 🪮 **Tara:** Taranırken mırlar.
- 📣 **Seslen:** Sana miyavlayarak cevap verir.
- 😴 **Uyut:** Kıvrılıp uyur. Dokununca esneyerek uyanır.
- **Sevmek:** Başına dokunup parmağını gezdir, mırlar. Çok uzun seversen sinirlenip tırnak atar 😾

Tokluk, su, mutluluk ve enerji zamanla azalır ve tarayıcıda kaydedilir.

## Yayınlama (GitHub Pages)

1. Bu dosyaları yeni bir GitHub deposuna yükle (`index.html`, `README.md`).
2. Depoda **Settings → Pages** bölümüne git.
3. **Source** olarak `Deploy from a branch`, dal olarak `main` ve klasör olarak `/ (root)` seç, kaydet.
4. Birkaç dakika sonra oyun `https://KULLANICI-ADIN.github.io/DEPO-ADI/` adresinde açılır.

## Teknik

- Tek dosya: `index.html`. Hiçbir dış kütüphane, resim ya da ses dosyası kullanmaz.
- 3D çizim WebGL2 ile yapılır. Kedi, tüy dokusu ve oda kodla üretilir.
- Bütün sesler (miyav, mırlama, mama, su) Web Audio ile tarayıcıda üretilir.
- Sesi duymak için başlangıçtaki düğmeye dokunmak gerekir. Telefonun sessiz modu kapalı olmalı.
