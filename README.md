# ispanyolca-kelime-kartlar-
🇪🇸 İspanyolca Kelime Pratik Uygulaması (Custom UI)

Bu proje, Python ve Tkinter kullanılarak geliştirilmiş, standart ve sıkıcı işletim sistemi pencerelerinden arındırılmış **tamamen özel tasarımlı** bir kelime ezberleme uygulamasıdır. 

Uygulamanın arayüzü Figma'da özel olarak tasarlanmış olup, kod aracılığıyla interaktif hale getirilmiştir.

## ✨ Özellikler

* **Aesthetic & Çerçevesiz Tasarım:** Windows/Mac'in klasik gri pencere çerçeveleri kodla yok edilmiş, yerine Figma'da tasarlanan sticker formunda özel bir arayüz giydirilmiştir.
* **Sürüklenebilir Pencere:** Çerçeve olmadığı için uygulamayı arka planın herhangi bir yerinden farenizle tutup ekranın istediğiniz yerine sürükleyebilirsiniz.
* **Görünmez Butonlar:** Tasarımı bozmamak adına Tkinter'ın klasik butonları yerine, Canvas (Tuval) sistemi kullanılarak arka planla bütünleşik tıklanabilir alanlar yaratılmıştır.

## 🚀 Nasıl Çalışır?

1. Uygulama açıldığında veri tabanından rastgele bir İspanyolca kelime ekrana gelir.
2. Anlamını tahmin ettikten sonra **"Cevabı Göster"** butonuna tıklayarak Türkçe karşılığını görebilirsiniz.
3. **"Sonraki"** butonuna tıklayarak döngüye devam edebilir, sağ üstteki özel **"X"** butonu ile uygulamayı kapatabilirsiniz.

## 📝 Kendi Kelimelerini Nasıl Eklersin?

Bu uygulama sadece İspanyolca ile sınırlı değil! İçindeki kelimeleri kendi çalıştığın kelimelerle, hatta başka bir dille bile kolayca değiştirebilirsin.

Kelimeleri değiştirmek için:
1. Proje klasöründeki `kelimeler.csv` dosyasını **Not Defteri** (Notepad) veya herhangi bir metin düzenleyici ile açın.
2. Her satıra önce yabancı kelimeyi, sonra araya **virgül (,)** koyarak Türkçe anlamını yazın. Boşluk bırakmanıza gerek yoktur.

**Örnek Format:**
```text
hola,merhaba
perro,köpek
gato,kedi
gracias,teşekkürler

    Dosyayı kaydedip kapattığınızda, uygulama otomatik olarak sizin yazdığınız yeni kelimeleri sormaya başlayacaktır! (Not: Türkçe karakterler veya İspanyolca özel harfler kullanıyorsanız dosyayı kaydederken UTF-8 formatında kaydettiğinizden emin olun).

🛠️ Kurulum ve Çalıştırma

Bu projeyi kendi bilgisayarınızda çalıştırmak için ekstra bir kütüphane indirmenize gerek yoktur. Sadece Python'un bilgisayarınızda kurulu olması yeterlidir.

    Projeyi bilgisayarınıza indirin (ZIP olarak veya git clone ile).

    Projenin bulunduğu klasörde şu resim dosyalarının eksiksiz olduğundan emin olun:

        arkaplan.png

        cevap_buton.png

        sonraki_buton.png

        kapat_buton.png

    Terminal (Komut İstemi) ekranından projenin olduğu klasöre gidin ve şu komutu çalıştırın:

Bash

python main.py

Bu proje, Python arayüz (GUI) programlama ve özel tasarım entegrasyonu pratikleri amacıyla geliştirilmiştir.

