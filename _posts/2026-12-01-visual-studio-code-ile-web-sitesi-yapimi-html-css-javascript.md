---
layout: post
title: "Visual Studio Code ile Web Sitesi Yapımı: HTML CSS JavaScript"
description: "Visual Studio Code ile sıfırdan web sitesi yapmayı öğrenin. HTML, CSS, JavaScript, Live Server ve SEO ayarlarını adım adım inceleyin."
date: 2026-12-01 19:20:02 +0300
categories: [Rehber]
---

# Visual Studio Code ile Web Sitesi Yapımı: HTML, CSS ve JavaScript Rehberi

Kendi internet sitesini hazırlamak isteyenlerin kullanabileceği en pratik araçlardan biri Microsoft Visual Studio Code'dur. Ücretsiz olarak indirilebilen bu kod editörü, HTML, CSS ve JavaScript dosyalarını tek bir çalışma ortamında düzenlemeyi sağlar.

Web sitesi geliştirmek için pahalı yazılımlara ihtiyaç duyulmaz. Temel programlama dillerini öğrendikten sonra VS Code kullanarak kişisel web sitesi, blog, kurumsal tanıtım sayfası veya küçük ölçekli web uygulamaları hazırlayabilirsiniz.

Visual Studio Code doğrudan bir web sitesi oluşturma servisi değildir. Tasarımı ve yazılım kodlarını hazırlamanıza yardımcı olan bir geliştirme ortamıdır. Hazırladığınız dosyaları daha sonra bir hosting hizmetine yükleyerek internet üzerinden yayınlayabilirsiniz.

Bu rehberde VS Code ile sıfırdan web sitesi oluşturmayı, HTML yapısını kurmayı, CSS ile tasarım hazırlamayı, JavaScript ile etkileşim eklemeyi ve projeyi tarayıcıda test etmeyi öğreneceksiniz.

## Web sitesi yapmak için hangi programlara ihtiyacınız var?

Basit bir web sitesi oluşturmak için öncelikle Visual Studio Code kurmanız yeterlidir. Bunun yanında internet tarayıcısı ve temel web teknolojileri hakkında bilgi sahibi olmanız gerekir.

Web geliştirmede kullanılan üç temel teknoloji vardır:

- HTML: Sayfanın içerik ve yapısını oluşturur.
- CSS: Renk, yazı tipi, boşluk ve sayfa tasarımını belirler.
- JavaScript: Sayfaya etkileşim ve dinamik özellikler kazandırır.

VS Code bu üç teknolojiyle çalışmak için uygun bir ortam sunar.

Programı indirmek için resmî adresi kullanabilirsiniz:

https://code.visualstudio.com/

## İlk web sitesi projesini oluşturma

Öncelikle bilgisayarınızda yeni bir klasör oluşturun. Örneğin klasörün adını `web-sitem` olarak belirleyin.

Visual Studio Code'u açın ve File menüsünden Open Folder seçeneğini kullanarak klasörü açın.

Explorer bölümünde üç dosya oluşturun:

- `index.html`
- `style.css`
- `script.js`

Bu dosyalar web sitesinin temel yapısını oluşturacaktır.

HTML dosyası sayfanın içeriğini, CSS dosyası tasarımını ve JavaScript dosyası etkileşim özelliklerini yönetecektir.

## HTML ile sayfanın temel yapısını hazırlama

HTML, web sayfalarının iskeletini oluşturan işaretleme dilidir.

`index.html` dosyasını açın ve aşağıdaki kodu ekleyin:

```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>İlk Web Sitem</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Benim Web Sitem</h1>
        <nav>
            <a href="#anasayfa">Ana Sayfa</a>
            <a href="#hakkimizda">Hakkımızda</a>
            <a href="#iletisim">İletişim</a>
        </nav>
    </header>

    <main>
        <section id="anasayfa">
            <h2>Web Siteme Hoş Geldiniz</h2>
            <p>Bu sayfa Visual Studio Code ile hazırlandı.</p>
            <button id="mesajButonu">Bana Tıkla</button>
            <p id="mesaj"></p>
        </section>

        <section id="hakkimizda">
            <h2>Hakkımızda</h2>
            <p>Bu bölümde web sitesi hakkında bilgiler bulunur.</p>
        </section>
    </main>

    <script src="script.js"></script>
</body>
</html>
```

Bu kod sayfanın başlık, menü, içerik ve etkileşim alanlarını oluşturur.

HTML etiketleri belirli görevler üstlenir. Örneğin `header` sayfanın üst bölümünü, `nav` gezinme menüsünü, `main` ana içeriği ve `section` içerik bölümlerini tanımlar.

## CSS ile web sitesine tasarım ekleme

HTML dosyasını hazırladıktan sonra görünümü CSS ile düzenleyebilirsiniz.

`style.css` dosyasını açın ve şu kodları ekleyin:

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f6f8;
    color: #222;
}

header {
    background: #172554;
    color: white;
    padding: 25px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
}

main {
    max-width: 1000px;
    margin: 30px auto;
    padding: 20px;
}

section {
    background: white;
    padding: 25px;
    margin-bottom: 20px;
    border-radius: 10px;
}

button {
    background: #2563eb;
    color: white;
    border: 0;
    padding: 12px 20px;
    border-radius: 6px;
    cursor: pointer;
}
```

Bu CSS kodları sayfanın arka planını, menüsünü, içerik alanlarını ve butonunu biçimlendirir.

CSS sayesinde aynı HTML yapısını kullanarak farklı tasarımlar hazırlayabilirsiniz. Renkler, yazı boyutları, kenar boşlukları ve sayfa genişliği kolayca değiştirilebilir.

## JavaScript ile web sitesine etkileşim ekleme

JavaScript, web sayfasındaki kullanıcı işlemlerine tepki verilmesini sağlar.

Örneğin bir butona tıklandığında ekranda mesaj gösterebilirsiniz.

`script.js` dosyasına şu kodu ekleyin:

```javascript
const buton = document.getElementById("mesajButonu");
const mesaj = document.getElementById("mesaj");

buton.addEventListener("click", function () {
    mesaj.textContent = "Visual Studio Code ile ilk etkileşimli sayfanızı hazırladınız!";
});
```

Sayfa açıldığında JavaScript dosyası çalışır. Kullanıcı butona bastığında mesaj alanının içeriği değiştirilir.

Bu küçük örnek, web sitelerinde kullanılan etkileşim mantığının temelini gösterir.

## Live Server eklentisi ile web sitesini görüntüleme

VS Code üzerinde hazırladığınız HTML dosyasını doğrudan tarayıcıda açabilirsiniz. Ancak geliştirme sırasında Live Server eklentisi kullanmak daha pratik olabilir.

Extensions bölümünü açın ve Live Server araması yapın. Eklentinin geliştiricisini ve açıklamasını kontrol ederek yükleyin.

Daha sonra `index.html` dosyasına sağ tıklayın ve Open with Live Server seçeneğini kullanın.

Tarayıcıda yerel bir adres açılır. HTML, CSS veya JavaScript dosyalarında değişiklik yaptığınızda sayfa genellikle otomatik olarak yenilenir.

Live Server bir geliştirme aracıdır. Hazırladığınız siteyi herkese açık internete yayınlamaz.

## Mobil uyumlu web sitesi hazırlama

Günümüzde ziyaretçilerin önemli bir bölümü internet sitelerine telefon ve tablet üzerinden erişir. Bu nedenle web sitesinin farklı ekran boyutlarına uyum sağlaması gerekir.

HTML dosyasındaki viewport etiketi mobil tarayıcıların sayfayı doğru ölçeklendirmesine yardımcı olur.

CSS tarafında medya sorguları kullanarak farklı ekranlar için tasarımlar oluşturabilirsiniz:

```css
@media (max-width: 600px) {
    header {
        padding: 15px;
    }

    nav a {
        display: block;
        margin: 12px;
    }

    main {
        padding: 10px;
    }

    section {
        padding: 15px;
    }
}
```

Bu örnekte ekran genişliği 600 pikselin altına düştüğünde menü bağlantıları alt alta sıralanır ve içerik boşlukları küçülür.

Mobil uyumluluk yalnızca ekran genişliğiyle ilgili değildir. Yazıların okunabilir olması, butonların rahat kullanılabilmesi ve sayfanın hızlı açılması da önemlidir.

## VS Code ile web sitesi SEO ayarları

Web sitesi hazırlarken arama motorları için temel teknik ayarları da yapmak gerekir.

HTML dosyasının `head` bölümünde sayfanın başlığını ve açıklamasını tanımlayabilirsiniz.

Örnek:

```html
<title>Ücretsiz Web Tasarım Rehberi</title>
<meta name="description" content="HTML, CSS ve JavaScript kullanarak Visual Studio Code ile web sitesi hazırlamayı öğrenin.">
```

Her sayfanın içeriğine uygun, benzersiz bir başlık ve açıklama kullanılması önerilir.

Ayrıca görsellerde açıklayıcı `alt` metinleri, sayfalarda anlaşılır başlık hiyerarşisi ve kullanıcıların kolay gezinebileceği bağlantılar bulunmalıdır.

Web sitesinin Google tarafından taranabilmesi için yayına alındıktan sonra robots.txt, sitemap.xml, canonical ve indeksleme ayarları da kontrol edilmelidir.

## Visual Studio Code ile PHP kullanmak

HTML, CSS ve JavaScript kullanarak statik web sayfaları hazırlayabilirsiniz. Kullanıcı girişi, veritabanı bağlantısı ve dinamik içerik yönetimi gibi işlemler için sunucu tarafında çalışan teknolojilere ihtiyaç duyulabilir.

PHP bu amaçla kullanılabilecek programlama dillerinden biridir.

PHP projelerinde VS Code kullanabilirsiniz. Bunun için bilgisayarınıza PHP çalışma ortamı kurmanız gerekir. Yerel geliştirme için PHP'nin kendi yerel sunucusu veya XAMPP gibi çözümler değerlendirilebilir.

Örneğin PHP dosyasında şu kod bulunabilir:

```php
<?php
echo "Merhaba, PHP!";
?>
```

PHP dosyalarının çalışması için uygun bir PHP çalışma ortamı gereklidir. HTML dosyalarında olduğu gibi yalnızca tarayıcıda açmak yeterli değildir.

## Hazırlanan web sitesi internete nasıl yüklenir?

Web sitesi tamamlandığında dosyaları bir hosting hesabına yükleyebilirsiniz.

Statik HTML, CSS ve JavaScript siteleri GitHub Pages gibi statik barındırma hizmetlerinde yayınlanabilir.

GitHub Pages resmî adresi:

https://pages.github.com/

PHP veya veritabanı gerektiren projelerde ise PHP ve MySQL desteği sunan bir hosting hizmeti gerekir.

Yayın öncesinde tüm bağlantıları, görselleri, mobil görünümü ve sayfa başlıklarını kontrol etmek önemlidir.
