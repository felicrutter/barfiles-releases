# BarFiles

**BarFiles**, Windows (x64) için Rust + GPUI ile yerel olarak derlenmiş, **Control Flow Guard (`/GUARD:CF`)** ile sertleştirilmiş, hızlı ve güvenli dosya yöneticisidir.

---

## İndir (Son Sürüm — v1.3.1)

**[BarFiles-Setup-1.3.1-x64.exe İndir (35.93 MB)](https://github.com/felicrutter/barfiles-releases/releases/latest/download/BarFiles-Setup-1.3.1-x64.exe)**

- Tüm sürümler: [Releases](https://github.com/felicrutter/barfiles-releases/releases)
- Güncelleme akışı: [`latest.json`](latest.json)

### SHA-256 Doğrulama
```text
CD218103A9DE0098DDF84E6D6D9FB27E7D28467571C40082287DD313F3608271  BarFiles-Setup-1.3.1-x64.exe
```

PowerShell ile doğrulamak için:
```powershell
Get-FileHash .\BarFiles-Setup-1.3.1-x64.exe -Algorithm SHA256
```

---

## Özellikler
- **Yüksek hız**: 100.000+ dosyalı klasörlerde donmadan çalışan arka plan indeksleyici ve GPU hızlandırmalı arayüz.
- **Sekmeler, çift panel, hızlı önizleme (DirectLook — Space tuşu)** ve yerleşik arşiv gezgini.
- **Uygulama içi 6'lı ikon seçici**: *Ayarlar → Görünüm → Uygulama simgesi* altından tek tıkla canlı ikon değiştirme (**Amber**, **Indigo**, **Mavi B**, **Zümrüt**, **Cam Mor**, **Cam Amber** veya özel `.ico`).
- **Güvenlik sertleştirmesi**: Statik CRT (`+crt-static`), ASLR (`dynamic_base`, `high_entropy_va`), DEP (`nx_compat`) ve Windows **Control Flow Guard (`guard_cf=enabled`)**.
- **Yönetici izni (UAC) gerektirmez**: Kullanıcı klasörüne (`%LOCALAPPDATA%\BarFiles\current\`) kurulur; Windows *Yüklü Uygulamalar* üzerinden tek tıkla kaldırılabilir.

---

## Kurulum Notu (Windows SmartScreen)
Uygulama bağımsız olarak derlendiği ve ücretli Authenticode sertifikasıyla imzalanmadığı için ilk çalıştırmada Windows SmartScreen uyarısı çıkabilir:
1. **"Ek bilgi"** (More info) bağlantısına tıklayın.
2. **"Yine de çalıştır"** (Run anyway) düğmesine basın.

---

## Lisans
Bu dağıtım [MIT Lisansı](LICENSE) kapsamındadır ve açık kaynak [RustyFiles](https://github.com/gelenmedya/rustyfiles) projesi temel alınarak özelleştirilmiştir.
