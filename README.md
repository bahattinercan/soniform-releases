# Soniform releases

Official download assets for Soniform desktop releases. This repository holds
release notes and binaries only; the application source stays private.

[English](#english) · [Türkçe](#türkçe)

## English

### Linux 1.1.0 (free desktop edition)

Released 2026-12-30 for x86_64. The Linux edition is free and includes the 7
free skins; it has no Store, purchases, account, Apple Music or equalizer UI.

- Dedicated release page: https://github.com/bahattinercan/soniform-releases/releases/tag/linux-v1.1.0
- Supported baseline: Ubuntu 22.04+, Linux Mint 21+, Debian 12+ (glibc 2.35 or newer)

| Asset | Size | SHA-256 |
|---|---|---|
| [`soniform-1.1.0-linux-x64.deb`](https://github.com/bahattinercan/soniform-releases/releases/download/linux-v1.1.0/soniform-1.1.0-linux-x64.deb) | 95 MB | `0a18184dafe694531a431dbea34377d4d3665d2f0adb53614797ee3b8a401481` |
| [`soniform-1.1.0-linux-x64.AppImage`](https://github.com/bahattinercan/soniform-releases/releases/download/linux-v1.1.0/soniform-1.1.0-linux-x64.AppImage) | 100 MB | `38a0585d6cc111aed00d42324327aa3adcefe868ed84d63807adbe345528081f` |

`SHA256SUMS` contains both hashes; verify downloads with `sha256sum -c SHA256SUMS`.

Install the Debian package (dependencies are declared by the package):

```bash
sudo apt install ./soniform-1.1.0-linux-x64.deb
soniform
```

Or run the AppImage:

```bash
chmod +x soniform-1.1.0-linux-x64.AppImage
./soniform-1.1.0-linux-x64.AppImage
```

The AppImage uses the host GTK 3, GL/EGL and GStreamer stack. Install
`gstreamer1.0-plugins-base`, `gstreamer1.0-plugins-good`,
`gstreamer1.0-plugins-bad`, `gstreamer1.0-plugins-ugly` and
`gstreamer1.0-libav` for full codec and radio support. On systems without FUSE
2, run `APPIMAGE_EXTRACT_AND_RUN=1 ./soniform-1.1.0-linux-x64.AppImage`.

Read more at https://soniform.com.tr/. Privacy policy:
https://soniform.com.tr/privacy/. Account and data deletion:
https://soniform.com.tr/account-deletion/.

The binaries are proprietary software by Ercan Labs. All rights reserved.

## Türkçe

### Linux 1.1.0 (ücretsiz masaüstü sürümü)

30 Aralık 2026'da x86_64 için yayımlandı. Linux sürümü ücretsizdir ve 7
ücretsiz skini içerir; mağaza, satın alma, hesap, Apple Music veya ekolayzer
arayüzü yoktur.

- Sürüm sayfası: https://github.com/bahattinercan/soniform-releases/releases/tag/linux-v1.1.0
- Desteklenen taban: Ubuntu 22.04+, Linux Mint 21+, Debian 12+ (glibc 2.35 veya üzeri)

| Dosya | Boyut | SHA-256 |
|---|---|---|
| [`soniform-1.1.0-linux-x64.deb`](https://github.com/bahattinercan/soniform-releases/releases/download/linux-v1.1.0/soniform-1.1.0-linux-x64.deb) | 95 MB | `0a18184dafe694531a431dbea34377d4d3665d2f0adb53614797ee3b8a401481` |
| [`soniform-1.1.0-linux-x64.AppImage`](https://github.com/bahattinercan/soniform-releases/releases/download/linux-v1.1.0/soniform-1.1.0-linux-x64.AppImage) | 100 MB | `38a0585d6cc111aed00d42324327aa3adcefe868ed84d63807adbe345528081f` |

`SHA256SUMS` iki özeti de içerir; indirilen dosyaları `sha256sum -c SHA256SUMS`
ile doğrulayın.

Debian paketini kurun (bağımlılıklar paket tarafından bildirilir):

```bash
sudo apt install ./soniform-1.1.0-linux-x64.deb
soniform
```

Ya da AppImage dosyasını çalıştırın:

```bash
chmod +x soniform-1.1.0-linux-x64.AppImage
./soniform-1.1.0-linux-x64.AppImage
```

AppImage, sistemdeki GTK 3, GL/EGL ve GStreamer yığınını kullanır. Tam codec
ve radyo desteği için `gstreamer1.0-plugins-base`, `gstreamer1.0-plugins-good`,
`gstreamer1.0-plugins-bad`, `gstreamer1.0-plugins-ugly` ve
`gstreamer1.0-libav` paketlerini kurun. FUSE 2 olmayan sistemlerde
`APPIMAGE_EXTRACT_AND_RUN=1 ./soniform-1.1.0-linux-x64.AppImage` kullanın.

Ayrıntılar: https://soniform.com.tr/. Gizlilik politikası:
https://soniform.com.tr/privacy/. Hesap ve veri silme:
https://soniform.com.tr/account-deletion/.

İkililer Ercan Labs'ın tescilli (proprietary) yazılımıdır. Tüm hakları saklıdır.
