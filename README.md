# 이화한국어 4급 어휘 цээжлэх апп

107 үг · 321 жишээ өгүүлбэр · 제1과 & 제2과

## GitHub Pages-д байршуулах заавар

### 1-р алхам — GitHub Repository үүсгэх
1. [github.com](https://github.com) нэвтрэх
2. **New repository** товчийг дарах
3. Repository нэр өгөх (жишээ: `ewha4-vocab`)
4. **Public** сонгох → **Create repository**

### 2-р алхам — Файлуудыг upload хийх
1. **"uploading an existing file"** холбоос дарах
2. Эдгээр файлуудыг бүгдийг drag & drop хийх:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
3. **"Commit changes"** дарах

### 3-р алхам — GitHub Pages идэвхжүүлэх
1. Repository → **Settings** таб
2. Зүүн талд **Pages** дарах
3. Source: **Deploy from a branch**
4. Branch: **main** → **/ (root)** → **Save**
5. Хэдэн минут хүлээвэл апп бэлэн болно

### 4-р алхам — Апп нээх
```
https://YOUR_USERNAME.github.io/ewha4-vocab/
```

### Гар утсанд суулгах (PWA)
**Android:** Chrome-д нээгээд → ⋮ цэс → "Дэлгэцэд нэмэх"  
**iPhone:** Safari-д нээгээд → Хуваалцах дүрс → "Нүүр дэлгэцэд нэмэх"

---
## Онцлог
- 🃏 Flashcard (карт) — 제1과/제2과/мэдэхгүй шүүлт, тоогоор шилжих
- 📝 MC тест — монгол орчуулгын 4 сонголт
- ✍️ TOPIK тест — өгүүлбэрийн хоосон зай бөглөх
- 📋 Жагсаалт — 3 жишээ өгүүлбэр, хайлт, шүүлт
- 💾 Дэвшил автоматаар хадгалагдана (localStorage)
- 📴 Интернэтгүй ч ажиллана (offline PWA)
