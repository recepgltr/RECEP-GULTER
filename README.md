# Eğitim Hayatım Boyunca Yazdığım Kodlar

Derslerde ve kendi çalışmalarımda yazdığım küçük programlar.

| Dosya | Dil | Açıklama |
|---|---|---|
| `SelectionSort` | C | Seçmeli sıralama (selection sort) algoritması |
| `QuickSort` | C | Hızlı sıralama (quick sort) algoritması |
| `Enigma` | C | Enigma makinesi mantığıyla metin şifreleme |
| `Şifreli Metin Yazma` | C | Basit metin şifreleme |
| `AMİRAL BATTI` | C | Konsolda Amiral Battı oyunu |
| `makale_ipynb_adlı_not_defterinin_kopyası.ipynb` | Python | Melanom (cilt kanseri) görüntü sınıflandırması: EfficientNetB0 ile transfer öğrenme (Google Colab) |

C dosyaları uzantısız kaydedilmiştir; derlemek için örneğin:

```bash
gcc -x c QuickSort -o quicksort && ./quicksort
```

`Enigma` ve `AMİRAL BATTI` Windows'a özgü `conio.h` kütüphanesini kullanır.
