---
layout: post
title: "Visual Studio Code İndirme ve Kurulum Rehberi 2026"
description: "Visual Studio Code nasıl indirilir ve kurulur? Windows, Mac ve Linux kurulum adımlarını, ilk ayarları ve gerekli eklentileri öğrenin."
date: 2026-12-01 19:19:17 +0300
categories: [Rehber]
---

# Visual Studio Code İndirme ve Kurulum Rehberi: Windows, Mac ve Linux

Yazılım geliştirmek, web sitesi hazırlamak veya programlama öğrenmek isteyenlerin ihtiyaç duyduğu temel araçlardan biri kod editörüdür. Microsoft tarafından geliştirilen Visual Studio Code, sunduğu özellikler ve geniş eklenti desteği sayesinde dünyanın en çok tercih edilen kod editörleri arasında yer alır. Ücretsiz olarak indirilebilen bu program Windows, macOS ve Linux işletim sistemlerinde kullanılabilir.

Visual Studio Code, yalnızca profesyonel yazılımcılar için değil, programlamaya yeni başlayan kullanıcılar için de uygun bir çalışma ortamı sunar. HTML, CSS, JavaScript, Python, PHP, Java, C++ ve Go gibi birçok programlama diliyle çalışabilir. Ayrıca Git ve GitHub entegrasyonu, entegre terminal, otomatik kod tamamlama ve hata ayıklama özellikleri sayesinde yazılım geliştirme sürecini kolaylaştırır.

Bu rehberde Visual Studio Code'un nereden indirileceğini, Windows bilgisayara nasıl kurulacağını, ilk ayarların nasıl yapılacağını ve programın ilk kez nasıl kullanılacağını adım adım anlatıyoruz.

## Visual Studio Code nedir?

Visual Studio Code, Microsoft tarafından geliştirilen ücretsiz bir kaynak kodu düzenleyicisidir. Kısaca VS Code olarak bilinen program, yazılım dosyalarını düzenlemek ve projeleri yönetmek amacıyla kullanılır.

Klasik metin editörlerinden farklı olarak programlama dillerini tanıyabilir, kodları renklendirebilir ve yazarken otomatik öneriler sunabilir. Kullanıcılar eklentiler aracılığıyla editörün özelliklerini genişletebilir.

Visual Studio Code'un öne çıkan özellikleri şunlardır:

- Birden fazla programlama dili desteği
- Otomatik kod tamamlama
- Kod renklendirme ve biçimlendirme
- Entegre terminal
- Git sürüm kontrolü
- Hata ayıklama araçları
- Eklenti mağazası
- Proje ve klasör yönetimi
- Özelleştirilebilir tema ve görünüm
- Yapay zekâ destekli geliştirme araçlarıyla entegrasyon

VS Code tek başına her programlama dilinin çalışma ortamını içermez. Örneğin Python kodu çalıştırmak için bilgisayarda Python kurulması gerekir. Node.js projeleri için de Node.js çalışma ortamı gereklidir.

## Visual Studio Code nereden indirilir?

Programı indirmek için Microsoft'un resmî internet sitesini kullanmak önemlidir. Üçüncü taraf indirme siteleri yerine doğrudan geliştiricinin sunduğu kurulum dosyasını tercih etmek güvenlik açısından daha doğru bir yaklaşımdır.

Resmî indirme adresi:

https://code.visualstudio.com/

Siteyi açtığınızda işletim sisteminize uygun indirme seçeneğini görebilirsiniz. Windows, macOS ve Linux için farklı paketler sunulur.

Windows kullanıcıları genellikle User Installer veya System Installer seçenekleriyle karşılaşır. User Installer, programı mevcut kullanıcı hesabına kurar. System Installer ise uygun izinlerle bilgisayardaki tüm kullanıcılar için kurulum yapılmasını sağlar.

Mac kullanıcıları kendi işlemci mimarilerine uygun sürümü seçebilir. Linux kullanıcıları ise kullandıkları dağıtıma göre DEB, RPM veya diğer kurulum seçeneklerinden yararlanabilir.

## Windows bilgisayara Visual Studio Code kurulumu

Windows işletim sisteminde kurulum işlemi birkaç dakika içerisinde tamamlanabilir.

Öncelikle resmî web sitesinden Windows kurulum dosyasını indirin. İndirme tamamlandıktan sonra dosyaya çift tıklayarak kurulum sihirbazını başlatın.

Kurulum sırasında lisans sözleşmesini kabul edin. Daha sonra programın yükleneceği klasörü belirleyebilirsiniz. Varsayılan kurulum konumunu değiştirmek zorunda değilsiniz.

Ek görevler ekranında bazı seçenekler sunulur. Bunların arasında masaüstü simgesi oluşturma, Windows sağ tıklama menüsüne VS Code ekleme ve PATH değişkenine programın eklenmesi gibi seçenekler bulunabilir.

Özellikle PATH seçeneği kullanışlıdır. Bu seçenek etkinleştirildiğinde Windows terminalinden `code` komutunu kullanarak Visual Studio Code'u başlatabilirsiniz.

Kurulum ayarlarını tamamladıktan sonra Install düğmesine tıklayın. İşlem bittiğinde programı hemen çalıştırabilirsiniz.

## İlk açılışta yapılması gereken ayarlar

Visual Studio Code ilk kez açıldığında karşınıza bir başlangıç ekranı çıkar. Bu ekranda tema seçimi, klavye ayarları, eklentiler ve bazı temel kullanım önerileri bulunabilir.

İlk olarak çalışma ortamının görünümünü düzenleyebilirsiniz. Koyu tema özellikle uzun süre kod yazan kullanıcılar tarafından tercih edilir. Açık tema ise aydınlık ortamlarda daha rahat olabilir.

Tema değiştirmek için Ctrl + Shift + P tuşlarına basın. Açılan komut paletine Color Theme yazın ve listeden istediğiniz temayı seçin.

Daha sonra yazı boyutunu ayarlayabilirsiniz. Settings bölümünde Editor: Font Size seçeneğini kullanarak kodların ekrandaki büyüklüğünü değiştirebilirsiniz.

Otomatik kaydetme özelliği de başlangıçta etkinleştirilebilecek seçenekler arasındadır. File menüsünden Auto Save özelliğini açarak dosyaların belirli durumlarda otomatik kaydedilmesini sağlayabilirsiniz.

## Visual Studio Code arayüzü nasıl kullanılır?

VS Code arayüzü farklı çalışma bölümlerinden oluşur.

Sol taraftaki Explorer bölümü proje klasörlerini ve dosyaları gösterir. Buradan yeni dosya oluşturabilir, klasör ekleyebilir veya mevcut dosyaları açabilirsiniz.

Editor alanı kod yazdığınız ana bölümdür. Birden fazla dosyayı sekmeler halinde açabilirsiniz.

Activity Bar, sol kenarda yer alır. Dosya gezgini, arama, kaynak kontrolü, hata ayıklama ve eklenti yönetimi gibi bölümlere ulaşmanızı sağlar.

Alt kısımdaki Panel bölümünde terminal, hata çıktıları ve sorunlar görüntülenebilir.

Status Bar ise dosya türü, satır numarası, sütun bilgisi ve Git durumu gibi ayrıntıları gösterir.

## İlk dosyanızı oluşturun

Programı öğrenmek için basit bir HTML dosyası oluşturabilirsiniz.

Öncelikle bilgisayarınızda `ilk-projem` adında bir klasör hazırlayın. VS Code'u açın ve File menüsünden Open Folder seçeneğini kullanarak bu klasörü seçin.

Explorer alanında New File seçeneğine tıklayın ve dosyanın adını `index.html` olarak belirleyin.

Dosyanın içerisine şu kodu yazın:

```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>İlk Web Sayfam</title>
</head>
<body>
    <h1>Merhaba Dünya!</h1>
    <p>Visual Studio Code kullanmayı öğreniyorum.</p>
</body>
</html>
```

Ctrl + S tuşlarıyla dosyayı kaydedin. Daha sonra dosyayı tarayıcıda açarak hazırladığınız sayfayı görüntüleyebilirsiniz.

## İlk kurulması gereken Visual Studio Code eklentileri

VS Code'un eklenti sistemi, programı kişisel ihtiyaçlarınıza göre geliştirebilmenizi sağlar.

Extensions simgesine tıklayarak eklenti mağazasını açabilirsiniz.

Başlangıç için şu eklentileri değerlendirebilirsiniz:

**Live Server:** HTML dosyalarını yerel sunucu üzerinden görüntülemeye yardımcı olur.

**Prettier:** Kodların belirli biçimlendirme kurallarına göre düzenlenmesini sağlar.

**Python:** Python geliştirme sürecinde otomatik tamamlama ve hata ayıklama gibi özelliklere yardımcı olur.

**PHP Intelephense:** PHP kodları için otomatik tamamlama ve kod analizi sunar.

**ESLint:** JavaScript ve TypeScript projelerinde kod kalitesini denetler.

**GitLens:** Git geçmişi ve değişikliklerini daha ayrıntılı incelemenizi sağlar.

Eklentileri yüklerken geliştirici bilgilerini ve güncelleme tarihlerini kontrol etmek faydalıdır.

## Visual Studio Code kurulumu için sistem gereksinimleri

VS Code çok ağır bir program olmamakla birlikte kullanılacak projelerin büyüklüğü bilgisayar ihtiyacını değiştirebilir.

Basit HTML, CSS ve JavaScript projeleri için standart bir bilgisayar yeterli olabilir. Büyük yazılım projelerinde ise daha fazla RAM ve hızlı depolama alanı çalışma deneyimini iyileştirir.

Python, PHP veya Go gibi dillerde kod yazmak için editörün yanında ilgili programlama ortamının da kurulması gerekir.

Örneğin Python kullanacaksanız Python'un resmî sitesinden uygun sürümü indirmeniz gerekir:

https://www.python.org/

Node.js projeleri için:

https://nodejs.org/

Git kurulumu için:

https://git-scm.com/

## Visual Studio Code güncelleme işlemi

Programın güncel tutulması güvenlik, performans ve yeni özelliklerden yararlanmak açısından önemlidir.

VS Code genellikle güncellemeleri kontrol edebilir ve kullanılabilir bir sürüm bulunduğunda kullanıcıya bildirim gösterebilir.

Güncellemeleri kontrol etmek için Help menüsündeki Check for Updates seçeneğini kullanabilirsiniz. İşletim sistemine göre güncelleme yöntemi farklılık gösterebilir.

Kurulum dosyasını yeniden indirerek güncelleme yapmak da mümkündür. Ancak öncelikle mevcut kurulumun güncelleme mekanizmasını kullanmak daha kolaydır.

## Sık karşılaşılan kurulum sorunları

Bazı kullanıcılar kurulum sonrasında terminalden `code` komutunu çalıştıramayabilir. Bunun nedeni PATH ayarının etkinleştirilmemiş olması olabilir. Kurulum seçeneklerini kontrol etmek veya programı yeniden kurmak gerekebilir.

Bir diğer sorun eklentilerin çalışmamasıdır. Bu durumda eklentinin desteklediği VS Code sürümü ve gerekli bağımlılıklar kontrol edilmelidir.

Program açılmıyorsa kurulum dosyasının doğru indirildiğinden emin olun. Gerekirse resmî siteden güncel kurulum paketini yeniden indirerek kurulumu tekrarlayın.
