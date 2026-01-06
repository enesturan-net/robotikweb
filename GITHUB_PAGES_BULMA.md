# GitHub Pages'i Bulma - Adım Adım Görsel Rehber

## 🎯 GitHub Pages Nerede?

### Adım 1: Repository Sayfanıza Gidin
GitHub'da repository'nizin ana sayfasına gidin:
```
https://github.com/[kullanıcı-adı]/[repo-adı]
```

### Adım 2: Settings Sekmesine Tıklayın
Repository sayfasının **üst kısmında** şu sekmeler görünür:
```
[Code] [Issues] [Pull requests] [Actions] [Projects] [Wiki] [Security] [Insights] [Settings]
                                                                                    ↑
                                                                              BURAYA TIKLA
```

### Adım 3: Sol Menüden "Pages" Seçin
Settings sayfasında **sol tarafta** bir menü görünür:
```
Settings
├── General
├── Access
├── Secrets and variables
├── Pages          ← BURAYA TIKLA
├── Environments
├── Webhooks
└── ...
```

### Adım 4: Pages Ayarlarını Yapın
"Pages" sayfasında şu bölümü göreceksiniz:

```
Build and deployment
┌─────────────────────────────────────────┐
│ Source                                   │
│ ○ None                                   │
│ ● Deploy from a branch  ← BUNU SEÇ      │
│                                          │
│ Branch: [main ▼]  ← BUNU SEÇ            │
│ Folder: [/ (root) ▼]  ← BUNU SEÇ       │
│                                          │
│                    [Save]  ← BURAYA TIK │
└─────────────────────────────────────────┘
```

### Adım 5: Canlı Linkinizi Bulun
"Save" butonuna tıkladıktan sonra:

1. **Birkaç dakika bekleyin** (genelde 1-2 dakika)
2. **Sayfayı yenileyin** (F5 veya Ctrl+R)
3. Sayfanın **en üstünde** yeşil bir kutu görünecek:

```
✓ Your site is live at https://[kullanıcı-adı].github.io/[repo-adı]
```

## ❓ Sorun Giderme

### "Pages" seçeneğini göremiyorum
1. Repository'nin **Public** olduğundan emin olun:
   - Settings → General → "Change visibility" → Public
2. Repository'nin **sahibi** olduğunuzdan emin olun

### "Save" butonu çalışmıyor
- Branch adınızı kontrol edin (genelde "main" veya "master")
- Repository'de dosyalar olduğundan emin olun

### Link görünmüyor
- Birkaç dakika daha bekleyin (GitHub Pages bazen 5-10 dakika sürebilir)
- Sayfayı yenileyin
- Tarayıcı cache'ini temizleyin

## 📱 Hızlı Erişim
Doğrudan Pages ayarlarına gitmek için:
```
https://github.com/[kullanıcı-adı]/[repo-adı]/settings/pages
```

Bu linki kendi bilgilerinizle değiştirip tarayıcıda açabilirsiniz!

