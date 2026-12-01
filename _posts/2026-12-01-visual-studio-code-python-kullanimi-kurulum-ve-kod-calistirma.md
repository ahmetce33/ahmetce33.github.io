---
layout: post
title: "Visual Studio Code Python Kullanımı: Kurulum ve Kod Çalıştırma"
description: "Visual Studio Code ile Python nasıl kullanılır? Python kurulumu, ilk program, eklentiler, sanal ortam, kütüphaneler ve hata ayıklama rehberi."
date: 2026-12-01 19:20:41 +0300
categories: [Rehber]
---

# Visual Studio Code Python Kullanımı: Kurulum, Kod Yazma ve Çalıştırma Rehberi

Python, öğrenmesi kolay ve geniş kullanım alanına sahip programlama dillerinden biridir. Web geliştirme, veri analizi, otomasyon, yapay zekâ ve makine öğrenmesi gibi farklı alanlarda kullanılabilir. Python ile programlama öğrenmek isteyenlerin tercih edebileceği araçlardan biri de Microsoft Visual Studio Code'dur.

Visual Studio Code, Python kodlarını yazmak, düzenlemek, çalıştırmak ve hatalarını incelemek için kullanılabilen ücretsiz bir geliştirme ortamıdır. Otomatik kod tamamlama, hata ayıklama, terminal ve eklenti desteği sayesinde Python projelerinin yönetimini kolaylaştırır.

Ancak VS Code tek başına Python yorumlayıcısı değildir. Python kodlarını çalıştırabilmek için bilgisayarınızda Python kurulmuş olmalıdır. Ayrıca VS Code üzerinde Python eklentisinin yüklenmesi önerilir.

Bu rehberde Windows bilgisayarda Python ve Visual Studio Code kurulumunu, ilk Python programını yazmayı, kodları çalıştırmayı, sanal ortam oluşturmayı ve hata ayıklama işlemlerini anlatıyoruz.

## Python nedir?

Python, okunabilir sözdizimi ve geniş kütüphane desteğiyle tanınan genel amaçlı bir programlama dilidir.

Python kullanılarak basit hesaplama programlarından büyük veri analiz sistemlerine kadar farklı uygulamalar geliştirilebilir.

Python'un kullanım alanları şunlardır:

- Web uygulamaları
- Dosya ve klasör otomasyonu
- Veri analizi
- Yapay zekâ ve makine öğrenmesi
- Web kazıma ve veri toplama
- API geliştirme
- Masaüstü uygulamaları
- Test otomasyonu

Python'un açık kaynaklı olması ve geniş geliştirici topluluğu, öğrenme sürecinde kaynak bulmayı kolaylaştırır.

## Python nasıl indirilir?

Python'u indirmek için resmî internet sitesini kullanabilirsiniz:

https://www.python.org/downloads/

Windows kullanıcıları indirme sayfasından uygun Python sürümünü seçerek kurulum dosyasını indirebilir.

Kurulum dosyasını çalıştırdığınızda önemli bir seçenekle karşılaşabilirsiniz: Add Python to PATH.

Bu seçeneğin etkinleştirilmesi, Python komutlarının terminal üzerinden çalıştırılmasını kolaylaştırır.

Daha sonra Install Now seçeneğiyle kurulumu tamamlayabilirsiniz.

Kurulumdan sonra Windows terminalini açın ve şu komutu yazın:

```bash
python --version
```

Python sürüm numarası görüntüleniyorsa temel kurulum başarılı olmuş demektir.

Bazı Windows sistemlerinde `python` yerine `py` komutu kullanılabilir.

## Visual Studio Code kurulumu

Python kurulduktan sonra Visual Studio Code'u indirmeniz gerekir.

Resmî adres:

https://code.visualstudio.com/

Kurulum tamamlandığında programı açın ve Extensions bölümüne girin.

Arama kutusuna Python yazın. Microsoft tarafından yayımlanan Python eklentisini yükleyin.

Bu eklenti Python dosyalarıyla çalışmayı kolaylaştırır. Kod tamamlama, hata ayıklama ve Python yorumlayıcısı seçimi gibi özelliklerden yararlanabilirsiniz.

İhtiyaca göre Python dil sunucusu ve diğer geliştirme bileşenleri de kullanılabilir.

## İlk Python projesini oluşturma

Bilgisayarınızda `python-projem` adında yeni bir klasör oluşturun.

VS Code'u açın ve File > Open Folder seçeneğiyle bu klasörü açın.

Explorer bölümünden New File seçeneğine tıklayın ve dosya adını `main.py` olarak belirleyin.

Dosyanın içerisine şu kodu yazın:

```python
print("Merhaba Dünya!")
print("Python öğrenmeye başladım.")
```

Ctrl + S tuşlarıyla dosyayı kaydedin.

Bu program iki satırlık metni ekrana yazdırır.

## Python kodu VS Code üzerinden nasıl çalıştırılır?

Python dosyasını çalıştırmak için birden fazla yöntem bulunur.

İlk yöntem, VS Code terminalini kullanmaktır. Üst menüden Terminal > New Terminal seçeneğini açın.

Terminalde proje klasöründe olduğunuzdan emin olun ve şu komutu çalıştırın:

```bash
python main.py
```

Python kurulumunuz `py` komutunu kullanıyorsa şu şekilde çalıştırabilirsiniz:

```bash
py main.py
```

İkinci yöntem, Python eklentisinin sunduğu Run Python File seçeneğidir. Dosya açıkken editörün sağ üst tarafında bulunan çalıştırma simgesini veya ilgili komutu kullanabilirsiniz.

Çıktılar terminal bölümünde görüntülenir.

## VS Code üzerinde Python yorumlayıcısı seçme

Bilgisayarda birden fazla Python sürümü bulunabilir. Ayrıca farklı projeler için farklı sanal ortamlar kullanabilirsiniz.

VS Code içerisinde Ctrl + Shift + P tuşlarına basın.

Açılan komut alanına Python: Select Interpreter yazın.

Listeden kullanmak istediğiniz Python sürümünü veya sanal ortamı seçin.

Doğru yorumlayıcının seçilmesi, paketlerin bulunamaması ve sürüm uyumsuzluğu gibi sorunların önüne geçmeye yardımcı olur.

## Python değişkenleri ve temel kod örnekleri

Python öğrenirken ilk bilinmesi gereken konulardan biri değişkenlerdir.

Değişkenler, program içerisinde kullanılacak verileri saklamak için kullanılır.

Örnek:

```python
isim = "Ahmet"
yas = 25
fiyat = 149.90

print(isim)
print(yas)
print(fiyat)
```

Python'da metin, tam sayı, ondalıklı sayı ve mantıksal değer gibi farklı veri türleri bulunur.

Koşul ifadeleri sayesinde programın farklı durumlarda farklı işlemler yapması sağlanabilir:

```python
sayi = 10

if sayi > 5:
    print("Sayı beşten büyük.")
else:
    print("Sayı beş veya daha küçük.")
```

Döngüler ise belirli işlemleri tekrar etmek için kullanılır:

```python
for sayi in range(1, 6):
    print(sayi)
```

Bu kod 1 ile 5 arasındaki sayıları ekrana yazdırır.

## Python sanal ortamı oluşturma

Python projelerinde kullanılan kütüphanelerin birbirinden ayrılması için sanal ortam oluşturulması önerilir.

Sanal ortam, her projenin kendi bağımlılıklarını yönetmesini sağlar.

Proje klasörünün terminalinde şu komutu çalıştırabilirsiniz:

```bash
python -m venv .venv
```

Windows PowerShell üzerinde sanal ortamı etkinleştirmek için:

```powershell
.venv\Scripts\Activate.ps1
```

Komut isteminde ise:

```cmd
.venv\Scripts\activate.bat
```

Sanal ortam etkinleştirildiğinde terminalde ortamın adı görüntülenebilir.

VS Code genellikle proje klasöründeki sanal ortamı algılayabilir. Gerekirse Python: Select Interpreter komutuyla `.venv` ortamını seçebilirsiniz.

## Python kütüphaneleri nasıl yüklenir?

Python'un güçlü özelliklerinden biri üçüncü taraf kütüphanelerle genişletilebilmesidir.

Paket yüklemek için genellikle pip kullanılır.

Örneğin requests kütüphanesini yüklemek için:

```bash
python -m pip install requests
```

Kütüphaneyi Python kodunda kullanmak için:

```python
import requests

response = requests.get("https://example.com")

print(response.status_code)
```

Bu örnekte requests kütüphanesiyle bir web adresine HTTP isteği gönderilir.

Paketleri mümkün olduğunca sanal ortam içerisinde yüklemek, projelerin birbirinden bağımsız kalmasını sağlar.

## Visual Studio Code ile Python hata ayıklama

Python programlarında oluşan hataları bulmak için VS Code'un Debugging özelliklerinden yararlanabilirsiniz.

Örneğin kodun belirli bir satırında durmasını istiyorsanız satır numarasının sol tarafına tıklayarak breakpoint oluşturabilirsiniz.

Daha sonra Run and Debug bölümünü açarak programı hata ayıklama modunda çalıştırabilirsiniz.

Program durduğunda değişkenlerin değerlerini inceleyebilir, adım adım ilerleyebilir ve fonksiyonların nasıl çalıştığını takip edebilirsiniz.

Temel hata ayıklama seçenekleri şunlardır:

- Continue: Programı çalıştırmaya devam eder.
- Step Over: Mevcut satırı çalıştırıp sonraki satıra geçer.
- Step Into: Fonksiyonun içerisine girer.
- Step Out: Mevcut fonksiyondan çıkar.
- Restart: Programı yeniden başlatır.

Bu araçlar özellikle uzun Python projelerinde hataların kaynağını bulmayı kolaylaştırır.

## Python kodlarında sık karşılaşılan hatalar

Yeni başlayan kullanıcıların en sık karşılaştığı sorunlardan biri `ModuleNotFoundError` hatasıdır. Bu hata, kullanılmak istenen Python modülünün mevcut ortamda bulunmadığını gösterir.

İlgili paketi doğru Python ortamına yüklemek gerekir.

`SyntaxError` hatası kodun yazım kurallarına uygun olmadığını gösterir. Eksik parantez, yanlış tırnak veya hatalı ifade bu soruna neden olabilir.

`IndentationError` ise girinti düzenindeki hatalardan kaynaklanır. Python'da girintiler programın yapısını belirlediği için boşlukların doğru kullanılması önemlidir.

`NameError` hatası tanımlanmamış bir değişken veya isim kullanıldığında ortaya çıkabilir.

Hata mesajını dikkatlice incelemek, sorunun hangi dosyada ve hangi satırda olduğunu anlamaya yardımcı olur.

## Python projelerini GitHub'a yükleme

Python projesini GitHub üzerinde saklamak için Git sürüm kontrol sisteminden yararlanabilirsiniz.

Öncelikle proje klasöründe Git deposu oluşturun:

```bash
git init
git add .
git commit -m "İlk Python projesi"
```

Daha sonra GitHub üzerinde yeni bir depo oluşturup yerel projenizi bu depoya bağlayabilirsiniz.

Python projelerinde sanal ortam klasörünü GitHub'a yüklememek için `.gitignore` dosyası oluşturabilirsiniz.

Örnek:

```text
.venv/
__pycache__/
*.pyc
.env
```

Özellikle API anahtarları ve parolalar gibi hassas bilgileri GitHub'a yüklememek gerekir.
