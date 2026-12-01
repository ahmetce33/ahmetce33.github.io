---
layout: post
title: "GitHub Pages ile Ücretsiz Blog ve Rehber Sitesi Kurulumu"
description: "Jekyll ve GitHub Pages kullanarak hızlı, SEO uyumlu, koyu/açık temalı ve ücretsiz bir teknik blog nasıl açılır?"
date: 2026-12-01 21:45:00 +0300
categories: [Rehber]
tags: [github-pages, jekyll, blog, seo]
---

Bu yazı, `ahmetce33.github.io` sitesinin ilk örnek rehberidir. Temiz URL yapısı (`/:title/`), otomatik içindekiler tablosu, kod kopyalama düğmesi ve koyu/açık tema desteğiyle teknik makale ve rehber paylaşımı için hazırlanmıştır.

## Yeni Yazı Nasıl Eklenir?

Siteye yeni bir rehber veya makale eklemek için `_posts/` klasörü içine aşağıdaki formatta bir Markdown (`.md`) dosyası oluşturmanız yeterlidir:

```text
_posts/2026-12-02-yeni-yazi-basligi.md
```

Dosyanın en üstüne şu başlık bloğunu (Front Matter) ekleyin:

```yaml
---
layout: post
title: "Yeni Yazı Başlığı"
description: "Kısa özet açıklaması."
date: 2026-12-02 10:00:00 +0300
categories: [Rehber]
tags: [ornek, etiket]
---
```

> **Not:** Yazıyı GitHub'a gönderdiğinizde (`git push`), GitHub Pages siteyi otomatik olarak derler ve birkaç saniye içinde canlıya alır.

## Yerleşik Özellikler

- **SEO ve Sitemap:** `jekyll-seo-tag` ve `jekyll-sitemap` ile otomatik `sitemap.xml` ve OpenGraph meta etiketleri üretilir.
- **İçindekiler Tablosu:** Yazıda 2 veya daha fazla `##` / `###` başlığı olduğunda üst kısımda otomatik oluşur.
- **Kod Kopyalama:** Her kod bloğunun sağ üstünde tek tıkla kopyalama düğmesi yer alır.
- **Açık / Koyu Tema:** Sağ üstteki düğme ile kullanıcı tercihini hatırlar.
