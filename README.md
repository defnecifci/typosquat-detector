# Typosquatting Detector (Offline)

Basit, API'siz bir **typosquatting varyasyon üretici**.  
Verilen alan adından (örn. `example.com`) muhtemel phishing/typosquat adaylarını üretir.  
Tamamen **offline** çalışır, WHOIS/DNS sorgusu yapmaz.

## ✨ Özellikler
- Leet/homoglyph değişimleri (ör. `o→0`, `a→@`, `s→$`)
- Harf atma (*omission*), yan yana harf değişimi (*transposition*), harf çiftleme (*duplication*)
- QWERTY yakın tuş hataları
- Tire/alt çizgi eklemeleri
- Alt-domain varyasyonları: `login.`, `secure.`, `verify.` …
- Alternatif TLD önerileri: `.com`, `.net`, `.org`, `.io`, `.co`, `.app`, `.shop`
- Basit önek/sonek: `my<domain>`, `get<domain>`, `<domain>secure`, `<domain>pay`

## 🚀 Kullanım
```bash
# Tek domain
python typosquat_generator.py example.com

# Birden fazla domain
python typosquat_generator.py example.com valleyofwolves.com

# stdin ile (örnek dosyadan)
cat domains.txt | python typosquat_generator.py --stdin

# Çıktıyı dosyaya yaz
python typosquat_generator.py example.com -o out.txt

