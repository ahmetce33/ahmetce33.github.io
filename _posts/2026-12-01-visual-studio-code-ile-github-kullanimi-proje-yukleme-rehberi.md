---
layout: post
title: "Visual Studio Code ile GitHub Kullanımı: Proje Yükleme Rehberi"
description: "Visual Studio Code ile GitHub nasıl kullanılır? Git kurulumu, depo oluşturma, kod yükleme, commit, push ve GitHub Pages yayınlama adımlarını öğrenin."
date: 2026-12-01 19:21:45 +0300
categories: [Rehber]
---

# Visual Studio Code ile GitHub Kullanımı: Proje Oluşturma, Kod Yükleme ve Yönetme

Yazılım geliştirme sürecinde hazırlanan kodların güvenli şekilde saklanması, değişikliklerin takip edilmesi ve farklı bilgisayarlardan erişilebilir olması önemlidir. Git ve GitHub, bu işlemleri gerçekleştirmek için kullanılan en yaygın araçlar arasındadır.

Microsoft Visual Studio Code, Git desteğini kendi arayüzünde sunar. Böylece kullanıcılar terminal komutlarının yanında grafik arayüz üzerinden de değişiklikleri görüntüleyebilir, commit oluşturabilir ve projelerini yönetebilir.

GitHub ise Git depolarını internet üzerinde barındıran bir platformdur. Projelerinizi burada saklayabilir, başkalarıyla paylaşabilir ve ekip çalışmalarına katılabilirsiniz.

Bu rehberde Visual Studio Code ile Git ve GitHub bağlantısı kurmayı, yeni depo oluşturmayı, kod yüklemeyi, değişiklikleri takip etmeyi ve projelerinizi yönetmeyi adım adım inceliyoruz.

## Git nedir?

Git, yazılım projelerindeki değişiklikleri takip etmeye yarayan dağıtık bir sürüm kontrol sistemidir.

Bir projede zaman içerisinde çok sayıda dosya değişebilir. Git sayesinde bu değişiklikleri kayıt altına alabilir, önceki sürümlerle karşılaştırabilir ve gerektiğinde eski bir sürüme dönebilirsiniz.

Git'in temel avantajları şunlardır:

- Kod değişikliklerini takip etme
- Önceki sürümlere dönme
- Farklı geliştirme dalları oluşturma
- Ekip çalışmalarını kolaylaştırma
- Proje geçmişini saklama
- Değişiklikleri karşılaştırma

Git bilgisayarınıza kurulduktan sonra terminal veya Visual Studio Code üzerinden kullanılabilir.

Resmî indirme adresi:

https://git-scm.com/

## GitHub nedir?

GitHub, Git depolarının internet üzerinde saklanmasını ve yönetilmesini sağlayan bir platformdur.

GitHub üzerinde herkese açık veya özel depolar oluşturabilirsiniz. Açık depolar diğer kullanıcılar tarafından görüntülenebilir. Özel depolar ise erişim izinlerine göre sınırlandırılır.

GitHub şu amaçlarla kullanılabilir:

- Yazılım projelerini saklama
- Kodları yedekleme
- Ekip çalışması
- Hata ve geliştirme taleplerini takip etme
- Proje sürümlerini yayınlama
- Açık kaynak yazılım geliştirme
- GitHub Pages ile statik web sitesi yayınlama

Resmî adres:

https://github.com/

## Visual Studio Code ve Git kurulumu

Öncelikle bilgisayarınızda Visual Studio Code ve Git kurulu olmalıdır.

Visual Studio Code indirme adresi:

https://code.visualstudio.com/

Git indirme adresi:

https://git-scm.com/downloads

Kurulumdan sonra VS Code terminalini açın.

Git sürümünü kontrol etmek için:

```bash
git --version
```

Bir sürüm numarası görüntüleniyorsa Git komutu kullanılabilir durumdadır.

Git kullanıcı bilgilerini yapılandırmak için şu komutlardan yararlanabilirsiniz:

```bash
git config --global user.name "Kullanici Adi"
git config --global user.email "eposta@example.com"
```

Buradaki bilgileri kendi GitHub hesabınıza uygun şekilde belirleyebilirsiniz. Commit kayıtlarında bu bilgiler kullanılır.

## GitHub hesabı oluşturma

GitHub'ı kullanmak için platformda bir hesap oluşturmanız gerekir.

https://github.com/ adresini açın ve kayıt işlemini tamamlayın.

Hesabınızı oluşturduktan sonra yeni bir depo hazırlayabilirsiniz.

GitHub ana sayfasında New repository seçeneğine tıklayın.

Depo adını belirleyin. Örneğin `ilk-projem` adını kullanabilirsiniz.

Depoyu herkese açık veya özel olarak oluşturabilirsiniz. İsterseniz açıklama ekleyebilir ve README dosyası oluşturabilirsiniz.

Create repository seçeneğiyle depoyu tamamlayın.

## Visual Studio Code üzerinden proje açma

Öncelikle bilgisayarınızda yeni bir proje klasörü oluşturun.

VS Code'u açın ve File > Open Folder seçeneğiyle bu klasörü açın.

Örnek olarak `github-projem` adında bir klasör hazırlayabilirsiniz.

İçerisine `index.html` adında bir dosya oluşturun:

```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>GitHub Projem</title>
</head>
<body>
    <h1>Merhaba GitHub!</h1>
    <p>İlk projemi Visual Studio Code ile hazırladım.</p>
</body>
</html>
```

Dosyayı kaydedin.

Artık Git ile takip edilebilecek bir proje klasörünüz bulunuyor.

## VS Code üzerinden Git deposu başlatma

Sol taraftaki Source Control simgesine tıklayın.

Git henüz başlatılmamışsa Initialize Repository seçeneğini kullanabilirsiniz.

Alternatif olarak terminal üzerinden şu komutu çalıştırabilirsiniz:

```bash
git init
```

Bu işlem proje klasöründe Git deposu oluşturur.

Artık dosyalarda yaptığınız değişiklikleri takip edebilirsiniz.

## Dosyaları Git ile kaydetme

Git içerisinde dosya değişikliklerinin kayıt altına alınması için commit işlemi kullanılır.

Önce dosyaları takip alanına ekleyin:

```bash
git add .
```

Daha sonra commit oluşturun:

```bash
git commit -m "İlk proje kaydı"
```

Bu işlem mevcut değişiklikleri Git geçmişine kaydeder.

Visual Studio Code arayüzünden de Source Control bölümünde değişen dosyaları görebilir ve commit mesajı yazarak kayıt oluşturabilirsiniz.

Commit işlemi dosyaları otomatik olarak GitHub'a göndermez. Bunun için uzak depo bağlantısı ve push işlemi gerekir.

## Yerel projeyi GitHub'a bağlama

GitHub üzerinde daha önce oluşturduğunuz depoya ait adresi kopyalayın.

HTTPS bağlantısı örneği:

```text
https://github.com/kullaniciadi/ilk-projem.git
```

Terminal üzerinden şu komutu çalıştırın:

```bash
git remote add origin https://github.com/kullaniciadi/ilk-projem.git
```

Daha sonra ana dalı `main` olarak belirleyebilirsiniz:

```bash
git branch -M main
```

Kodları GitHub'a göndermek için:

```bash
git push -u origin main
```

İlk bağlantıda GitHub kimlik doğrulaması istenebilir. Hesabınızın güvenlik ayarlarına uygun yetkilendirme yöntemini kullanın.

İşlem tamamlandığında projeniz GitHub deposunda görüntülenebilir.

## Visual Studio Code ile değişiklikleri takip etme

Projede bir dosyayı değiştirdiğinizde VS Code Source Control bölümünde değişiklikler görüntülenir.

Örneğin `index.html` dosyasına yeni bir paragraf eklediğinizi düşünelim.

Dosyayı kaydettikten sonra Git değişikliği algılar. Source Control bölümünde dosyanın değiştiğini görebilirsiniz.

Dosyanın üzerine tıklayarak önceki sürümle yeni sürüm arasındaki farkları inceleyebilirsiniz.

Bu özellik özellikle büyük projelerde hangi satırların değiştirildiğini anlamayı kolaylaştırır.

## GitHub'a yeni değişiklik gönderme

Bir projede değişiklik yaptıktan sonra aşağıdaki işlemleri uygulayabilirsiniz:

```bash
git add .
git commit -m "Ana sayfa güncellendi"
git push
```

Bu komutlar sırasıyla değişiklikleri takip alanına ekler, commit oluşturur ve GitHub deposuna gönderir.

Başka bir bilgisayarda aynı projeyi kullanmak istiyorsanız depoyu klonlayabilirsiniz:

```bash
git clone https://github.com/kullaniciadi/ilk-projem.git
```

Bu işlem uzak depodaki projeyi yerel bilgisayarınıza indirir.

## GitHub Pages ile ücretsiz web sitesi yayınlama

GitHub'ın önemli özelliklerinden biri GitHub Pages hizmetidir.

GitHub Pages, uygun depolardaki statik web dosyalarını internet üzerinden yayınlamaya imkân tanır.

HTML, CSS ve JavaScript ile hazırladığınız bir siteyi bu hizmet üzerinden yayınlayabilirsiniz.

Öncelikle GitHub deponuzda web sitesi dosyalarının bulunduğundan emin olun.

Daha sonra depo sayfasındaki Settings bölümüne girin.

Pages seçeneğini açın.

Build and deployment bölümünde yayın kaynağını belirleyin. Çoğu basit proje için ana dal ve kök klasör seçilebilir.

Kaydetme işleminden sonra GitHub Pages yayın sürecini başlatır. İşlem tamamlandığında sitenizin adresi gösterilir.

GitHub Pages statik içerikler içindir. PHP veya sunucu tarafında çalışan MySQL uygulamalarını doğrudan çalıştırmak için uygun bir hosting hizmeti gerekir.

Resmî dokümantasyon:

https://docs.github.com/en/pages

## GitHub projelerinde güvenlik

GitHub kullanırken önemli bir konu da güvenliktir.

API anahtarları, veritabanı parolaları, özel erişim tokenları ve kişisel bilgiler açık depolara yüklenmemelidir.

Proje klasöründe `.gitignore` dosyası oluşturarak bazı dosyaların Git tarafından takip edilmesini engelleyebilirsiniz.

Örnek:

```text
.env
config.local.php
node_modules/
.venv/
__pycache__/
```

Bu liste projenizin teknolojisine göre düzenlenmelidir.

Önemli bir ayrıntı: Bir dosyanın `.gitignore` içerisine eklenmesi, daha önce Git tarafından takip edilmeye başlanan dosyayı otomatik olarak depodan kaldırmaz. Böyle bir durumda takip durumunun ayrıca düzenlenmesi gerekir.

## Git ve GitHub kullanımında sık karşılaşılan hatalar

**Git komutu bulunamadı:** Git kurulmamış veya PATH ayarı yapılmamış olabilir.

**Push işlemi reddedildi:** Uzak depoda yerel bilgisayarda bulunmayan değişiklikler olabilir. Önce uzak değişiklikleri incelemek gerekir.

**Kimlik doğrulama hatası:** GitHub bağlantısında yetkilendirme veya erişim izni sorunu bulunabilir.

**Yanlış depo adresi:** `git remote -v` komutuyla uzak depo adresini kontrol edebilirsiniz.

**Dosya yüklenmiyor:** `.gitignore` kuralları veya dosyanın takip durumu kontrol edilmelidir.

Git işlemlerini düzenli kullanmak, yazılım projelerinin daha güvenli ve kontrollü geliştirilmesini sağlar.
