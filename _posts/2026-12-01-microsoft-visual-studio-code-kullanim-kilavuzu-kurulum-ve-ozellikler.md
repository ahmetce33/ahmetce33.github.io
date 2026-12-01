---
layout: post
title: "Microsoft Visual Studio Code Kullanım Kılavuzu: Kurulum ve Özellikler"
description: "Microsoft Visual Studio Code nasıl kullanılır? Kurulum, eklentiler, terminal, GitHub bağlantısı, kod yazma ve hata ayıklama rehberini inceleyin."
date: 2026-12-01 19:16:49 +0300
categories: [Rehber]
---

# Microsoft Visual Studio Code Kullanım Kılavuzu: Kurulumdan İleri Seviye Özelliklere

Bilgisayar başında yazılım geliştirmek, web sitesi hazırlamak veya kod düzenlemek isteyenlerin en çok tercih ettiği programlardan biri Microsoft Visual Studio Code'dur. Genellikle VS Code olarak adlandırılan bu ücretsiz kod editörü, hem yeni başlayanlara hem de profesyonel yazılım geliştiricilere hitap eden çok sayıda özellik sunar.

Visual Studio Code; HTML, CSS, JavaScript, PHP, Python, Java, C++, Go ve daha pek çok programlama diliyle çalışabilir. Eklenti sistemi sayesinde editörün özelliklerini genişletmek, terminal üzerinden komut çalıştırmak, hata ayıklamak ve GitHub projelerini yönetmek mümkündür.

Bu rehberde Visual Studio Code'un nasıl indirileceğini, kurulacağını ve kullanılacağını adım adım ele alıyoruz. Ayrıca yeni başlayanların bilmesi gereken temel araçları, önemli klavye kısayollarını ve yazılım geliştirme sürecini kolaylaştıran özellikleri inceliyoruz.

## 1. Visual Studio Code nedir?

Visual Studio Code, Microsoft tarafından geliştirilen ücretsiz ve açık kaynaklı bir kod düzenleyicisidir. Windows, macOS ve Linux işletim sistemlerinde kullanılabilir.

Programın temel amacı, yazılım geliştiricilerin kod yazmasını, düzenlemesini, test etmesini ve projelerini yönetmesini kolaylaştırmaktır.

Visual Studio Code'u klasik metin editörlerinden ayıran özellikler şunlardır:

- Farklı programlama dilleri için kod renklendirme
- Otomatik kod tamamlama
- Hata ayıklama araçları
- Entegre terminal
- Git ve GitHub entegrasyonu
- Geniş eklenti kütüphanesi
- Proje ve klasör yönetimi
- Kod arama ve değiştirme
- Özelleştirilebilir görünüm

VS Code tek başına bütün programlama dillerinin derleyicisini veya çalışma ortamını içermez. Örneğin Python kodu çalıştırmak için bilgisayarda Python kurulması gerekebilir. Benzer şekilde Node.js projeleri için Node.js ortamına ihtiyaç duyulabilir.

## 2. Visual Studio Code nasıl indirilir?

Visual Studio Code'u indirmek için Microsoft'un resmî internet sitesini kullanmanız önerilir.

Resmî indirme adresi:

https://code.visualstudio.com/

Web sitesini açtıktan sonra kullandığınız işletim sistemine uygun indirme seçeneğini belirleyin.

Windows kullanıcıları genellikle Windows Installer sürümünü tercih edebilir. macOS ve Linux için de ayrı kurulum seçenekleri bulunur.

İndirme işlemi tamamlandığında kurulum dosyasını çalıştırarak kuruluma başlayabilirsiniz.

## 3. Visual Studio Code kurulumu

Windows işletim sisteminde kurulum oldukça basittir.

1. İndirdiğiniz kurulum dosyasını açın.
2. Lisans koşullarını kabul edin.
3. Kurulum konumunu belirleyin.
4. Ek görevler ekranındaki seçenekleri inceleyin.
5. Kurulum işlemini başlatın.
6. İşlem tamamlandığında VS Code'u açın.

Kurulum sırasında masaüstü kısayolu oluşturabilir ve Windows sağ tıklama menüsüne VS Code seçenekleri ekleyebilirsiniz.

Özellikle şu iki seçeneğin etkinleştirilmesi kullanışlıdır:

- Add to PATH: VS Code'un terminalden `code` komutuyla açılmasını sağlar.
- Add to context menu: Dosya ve klasörleri sağ tıklayarak VS Code ile açmanıza yardımcı olur.

Kurulum tamamlandıktan sonra programı Başlat menüsünden veya masaüstü kısayolundan çalıştırabilirsiniz.

## 4. VS Code arayüzünü tanıyalım

Visual Studio Code ilk açıldığında farklı bölümlerden oluşan bir çalışma ekranı karşınıza çıkar.

**Activity Bar:** Sol tarafta bulunan bu bölüm dosya gezgini, arama, kaynak kontrolü, hata ayıklama ve eklentilere erişim sağlar.

**Explorer:** Projenizdeki klasörleri ve dosyaları görüntüler. Yeni dosya ve klasör oluşturabilir, dosyaları yeniden adlandırabilir ve silebilirsiniz.

**Editor:** Kod yazdığınız ana çalışma alanıdır. Birden fazla dosyayı sekmeler üzerinden açabilirsiniz.

**Panel:** Editörün alt kısmında bulunur. Terminal, hata çıktıları, sorunlar ve diğer çalışma araçları burada görüntülenebilir.

**Status Bar:** Ekranın alt kısmında yer alır. Dosya türü, satır ve sütun numarası, girinti ayarları ve Git durumu gibi bilgiler gösterilir.

Bu bölümlerin konumları ve görünümü ayarlara göre değiştirilebilir.

## 5. İlk projenizi oluşturun

Visual Studio Code kullanmayı öğrenmenin en kolay yolu küçük bir proje oluşturmaktır.

Öncelikle bilgisayarınızda yeni bir klasör oluşturun. Örneğin klasörün adını `ilk-projem` olarak belirleyebilirsiniz.

Daha sonra VS Code'u açın ve şu adımları uygulayın:

1. File menüsüne tıklayın.
2. Open Folder seçeneğini seçin.
3. Oluşturduğunuz proje klasörünü açın.
4. Explorer bölümünden New File seçeneğine tıklayın.
5. Dosya adını `index.html` olarak belirleyin.

Dosyaya aşağıdaki HTML kodunu yazın:

```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>İlk Web Sitem</title>
</head>
<body>
    <h1>Merhaba Dünya!</h1>
    <p>İlk web sayfamı Visual Studio Code ile hazırladım.</p>
</body>
</html>
```

Dosyayı Ctrl + S tuşlarıyla kaydedin.

Bu dosyayı bir internet tarayıcısıyla açtığınızda hazırladığınız web sayfasını görebilirsiniz. Daha gelişmiş bir önizleme deneyimi için Live Server gibi bir VS Code eklentisi de kullanabilirsiniz.

## 6. Visual Studio Code eklentileri nasıl kurulur?

VS Code'un en güçlü özelliklerinden biri eklenti sistemidir. Eklentiler sayesinde editöre yeni özellikler ekleyebilirsiniz.

Sol taraftaki Extensions simgesine tıklayarak eklenti mağazasını açın. Arama kutusuna yüklemek istediğiniz eklentinin adını yazın ve Install seçeneğine tıklayın.

Başlangıç için değerlendirilebilecek bazı eklentiler şunlardır:

**Live Server:** HTML, CSS ve JavaScript ile hazırladığınız web sayfalarını yerel sunucu üzerinden görüntülemenizi sağlar.

**Prettier:** Kod biçimlendirme işlemlerini otomatikleştirir.

**Python:** Python geliştirme ortamı için Microsoft tarafından sunulan araçları sağlar.

**PHP Intelephense:** PHP kodlarında otomatik tamamlama, kod analizi ve gezinme özellikleri sunar.

**ESLint:** JavaScript ve TypeScript projelerinde kod kalitesini kontrol etmeye yardımcı olur.

**GitLens:** Git geçmişini, değişiklikleri ve kod katkılarını daha ayrıntılı incelemenizi sağlar.

**GitHub Copilot:** Yapay zekâ destekli kod önerileri ve geliştirme yardımı sunar. Kullanım koşulları ve ücretsiz erişim seçenekleri ayrıca kontrol edilmelidir.

Çok fazla eklenti kurmak yerine gerçekten ihtiyaç duyduğunuz araçları seçmeniz daha iyi bir çalışma deneyimi sağlayabilir.

## 7. Entegre terminal nasıl kullanılır?

Visual Studio Code'un içinde yerleşik bir terminal bulunur. Bu terminal sayesinde editörden ayrılmadan komut çalıştırabilirsiniz.

Terminali açmak için üst menüden Terminal > New Terminal seçeneğine tıklayın.

Windows sistemlerinde PowerShell veya Komut İstemi gibi terminaller kullanılabilir.

Örneğin Node.js kuruluysa terminale şu komutu yazabilirsiniz:

```bash
node --version
```

Python kuruluysa şu komutla sürümünü kontrol edebilirsiniz:

```bash
python --version
```

Proje klasöründe bulunan dosyaları görmek için Windows PowerShell'de şu komutu kullanabilirsiniz:

```powershell
Get-ChildItem
```

Terminal, özellikle web geliştirme, Python programlama, Node.js uygulamaları ve Git işlemleri için oldukça kullanışlıdır.

## 8. Kod otomatik tamamlama ve IntelliSense

IntelliSense, VS Code'un kod yazarken öneriler sunan akıllı yardım sistemidir.

Örneğin JavaScript yazarken bir nesnenin özelliklerini veya kullanılabilecek fonksiyonları otomatik olarak önerebilir.

Bu özellik sayesinde:

- Fonksiyon adlarını daha hızlı yazabilirsiniz.
- Değişken ve nesne özelliklerini görebilirsiniz.
- Parametre açıklamalarından yararlanabilirsiniz.
- Kod yazım hatalarını azaltabilirsiniz.

IntelliSense özellikleri kullanılan programlama diline ve kurulu eklentilere göre değişir.

## 9. Arama ve toplu değiştirme

Büyük projelerde belirli bir kelimeyi veya kod parçasını bulmak oldukça önemlidir.

VS Code'da açık dosyada arama yapmak için Ctrl + F tuşlarını kullanabilirsiniz.

Açık dosyada bulunan bir metni değiştirmek için Ctrl + H kısayolu kullanılabilir.

Tüm proje içerisinde arama yapmak için Ctrl + Shift + F tuşlarına basın.

Örneğin PHP projenizde geçen bir fonksiyon adını bütün dosyalarda bulabilir ve gerektiğinde değiştirebilirsiniz.

Toplu değiştirme işlemlerinde dikkatli olunmalıdır. Özellikle aynı kelimenin farklı işlevlerde kullanıldığı büyük projelerde değişiklikleri uygulamadan önce sonuçları kontrol etmek gerekir.

## 10. Git ve GitHub bağlantısı

Git, yazılım projelerindeki değişiklikleri takip etmeyi sağlayan sürüm kontrol sistemidir. GitHub ise Git depolarını internet üzerinde barındırmaya ve projeler üzerinde birlikte çalışmaya imkân tanıyan bir platformdur.

Visual Studio Code, Git desteğini kendi arayüzünde sunar.

Git kuruluysa Source Control bölümünden değişiklikleri görüntüleyebilir, dosyaları takip edebilir ve commit oluşturabilirsiniz.

Örnek temel Git komutları:

```bash
git init
git add .
git commit -m "İlk proje kaydı"
```

GitHub üzerinde bir depo oluşturduktan sonra yerel projenizi bu depoya bağlayabilirsiniz.

VS Code üzerinden GitHub hesabınıza giriş yaparak bazı depo ve iş birliği işlemlerini de gerçekleştirebilirsiniz.

Git kullanmak özellikle büyük projelerde önceki sürümlere dönmek, yapılan değişiklikleri karşılaştırmak ve yazılım geliştirme sürecini düzenli tutmak açısından önemlidir.

## 11. Hata ayıklama (Debugging)

Debugging, yazılım geliştirirken oluşan hataları bulmak ve çözmek için kullanılan işlemdir.

VS Code, desteklenen diller ve gerekli eklentiler aracılığıyla hata ayıklama özellikleri sunar.

Örneğin bir programın belirli satırında durmasını sağlamak için breakpoint ekleyebilirsiniz. Program çalışırken değişkenlerin değerlerini inceleyebilir ve kodun hangi sırayla yürütüldüğünü takip edebilirsiniz.

Hata ayıklama sürecinde kullanılan temel özellikler:

- Breakpoint: Kodun belirli bir satırda durmasını sağlar.
- Step Over: Mevcut satırı çalıştırıp sonraki satıra geçer.
- Step Into: Fonksiyonun içerisine girerek çalışmasını inceler.
- Continue: Programın çalışmasına devam eder.
- Variables: Programdaki değişkenlerin değerlerini gösterir.

Hata ayıklama araçlarının kullanılabilmesi için ilgili programlama dili için uygun çalışma ortamının ve hata ayıklama desteğinin bulunması gerekir.

## 12. Görünüm ve çalışma alanı ayarları

VS Code, kullanıcıların çalışma ortamını kendi tercihlerine göre düzenlemesine izin verir.

Settings bölümünden editörün görünümünü ve çalışma davranışlarını değiştirebilirsiniz.

Örneğin:

- Açık veya koyu tema seçebilirsiniz.
- Yazı tipi boyutunu değiştirebilirsiniz.
- Otomatik kaydetme özelliğini açabilirsiniz.
- Satır numaralarını etkinleştirebilirsiniz.
- Kod biçimlendirme ayarlarını düzenleyebilirsiniz.
- Dosya ve klasör görünümünü özelleştirebilirsiniz.

Komut paletini açmak için Ctrl + Shift + P tuşlarını kullanabilirsiniz. Buradan VS Code içerisindeki birçok ayara ve komuta hızlı şekilde ulaşabilirsiniz.

## 13. Bilinmesi gereken önemli klavye kısayolları

VS Code'da klavye kısayollarını öğrenmek günlük çalışma hızınızı artırabilir.

| Kısayol | Görevi |
|---|---|
| Ctrl + S | Dosyayı kaydetme |
| Ctrl + Shift + S | Farklı kaydetme |
| Ctrl + P | Dosya açma |
| Ctrl + Shift + P | Komut paletini açma |
| Ctrl + F | Dosyada arama |
| Ctrl + H | Bul ve değiştir |
| Ctrl + Shift + F | Projede arama |
| Ctrl + / | Satırı yorum satırı yapma |
| Alt + Yukarı/Aşağı | Satırı taşıma |
| Shift + Alt + F | Kodu biçimlendirme |
| Ctrl + ` | Terminali açma veya kapatma |
| Ctrl + B | Yan paneli gizleme veya gösterme |
| Ctrl + D | Sonraki eşleşmeyi seçme |

Kısayollar işletim sistemine ve klavye düzenine göre farklılık gösterebilir. macOS sistemlerinde birçok Ctrl kısayolunun karşılığı Command tuşuyla kullanılır.

## 14. Visual Studio Code ile hangi projeler geliştirilebilir?

VS Code yalnızca web sitesi hazırlamak için kullanılan bir program değildir. Farklı yazılım türlerinde de kullanılabilir.

**Web siteleri:** HTML, CSS, JavaScript ve PHP ile internet siteleri oluşturabilirsiniz.

**Python uygulamaları:** Otomasyon araçları, veri işleme programları ve çeşitli masaüstü uygulamaları geliştirebilirsiniz.

**Node.js projeleri:** Sunucu uygulamaları, API servisleri ve otomasyon sistemleri hazırlayabilirsiniz.

**Go uygulamaları:** Performans odaklı servisler, komut satırı araçları ve arka plan görevleri geliştirebilirsiniz.

**Mobil uygulama geliştirme:** Flutter gibi araçlarla mobil uygulama projeleri üzerinde çalışabilirsiniz.

**Yapay zekâ projeleri:** Python kütüphaneleri, yerel model servisleri ve API bağlantılarıyla yapay zekâ destekli uygulamalar oluşturabilirsiniz.

## 15. Visual Studio Code kullanırken karşılaşılabilecek sorunlar

Yeni başlayanlar bazı kurulum ve çalışma sorunlarıyla karşılaşabilir.

**Terminalde komut bulunamadı hatası:** Python, Node.js veya Git gibi programların kurulu olmaması ya da PATH ayarlarının yapılmaması nedeniyle oluşabilir.

**Eklenti çalışmıyor:** Eklentinin desteklediği programlama dili, bağımlılıkları ve VS Code sürümü kontrol edilmelidir.

**HTML sayfası açılmıyor:** Dosyanın doğru kaydedildiğinden ve uzantısının `.html` olduğundan emin olunmalıdır.

**Python kodu çalışmıyor:** Python'un kurulu olması ve VS Code içerisinde doğru yorumlayıcının seçilmesi gerekir.

**Git komutları çalışmıyor:** Bilgisayarda Git kurulumu ve terminalin doğru yapılandırılması gerekir.

Bu sorunların çoğu ilgili yazılımın kurulumunu ve ortam değişkenlerini kontrol ederek çözülebilir.

## Son değerlendirme

Microsoft Visual Studio Code, yazılım geliştirmeye başlamak isteyenlerden profesyonel geliştiricilere kadar geniş bir kullanıcı kitlesine hitap eden güçlü ve ücretsiz bir kod editörüdür.

Dosya yönetimi, otomatik kod tamamlama, terminal, Git entegrasyonu, hata ayıklama ve eklenti desteği sayesinde birçok farklı projede kullanılabilir.

Yeni başlayanlar önce basit bir HTML projesi oluşturarak editörü tanıyabilir. Daha sonra Python, PHP, JavaScript veya Go gibi programlama dillerine geçerek VS Code'un gelişmiş özelliklerinden yararlanabilir.
