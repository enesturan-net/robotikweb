# GitHub'a Yükleme ve Canlı Link Oluşturma

## 📦 Adım 1: GitHub Repository Oluşturma

1. GitHub.com'a giriş yapın (hesabınız yoksa ücretsiz oluşturun)
2. Sağ üstteki **"+"** butonuna tıklayın → **"New repository"** seçin
3. Repository adını girin (örn: `tmco-robotik-prototype`)
4. **Public** seçin (GitHub Pages için gerekli)
5. **"Initialize this repository with a README"** seçeneğini **işaretlemeyin**
6. **"Create repository"** butonuna tıklayın

## 💻 Adım 2: Projeyi GitHub'a Yükleme

### Yöntem 1: GitHub Desktop ile (Kolay)

1. [GitHub Desktop](https://desktop.github.com/) uygulamasını indirin ve kurun
2. GitHub Desktop'ta **"File" → "Add Local Repository"** seçin
3. Proje klasörünüzü seçin: `C:\Users\Enes\OneDrive\Desktop\Robotik Website`
4. Sol altta commit mesajı yazın: `"İlk commit - Modern tasarım prototipi"`
5. **"Commit to main"** butonuna tıklayın
6. **"Publish repository"** butonuna tıklayın
7. Repository adını onaylayın ve **"Publish repository"** deyin

### Yöntem 2: Komut Satırı ile (Terminal/PowerShell)

Proje klasörünüzde şu komutları sırayla çalıştırın:

```bash
# Git'i başlat
git init

# Tüm dosyaları ekle
git add .

# İlk commit
git commit -m "İlk commit - Modern tasarım prototipi"

# GitHub repository'nizi ekleyin (repository URL'inizi kullanın)
git remote add origin https://github.com/[KULLANICI-ADI]/[REPO-ADI].git

# Ana branch'i ayarlayın
git branch -M main

# GitHub'a gönder
git push -u origin main
```

**Not:** `[KULLANICI-ADI]` ve `[REPO-ADI]` kısımlarını kendi bilgilerinizle değiştirin.

## 🌐 Adım 3: GitHub Pages ile Canlı Link Oluşturma

1. GitHub'da repository'nize gidin
2. Üst menüden **"Settings"** sekmesine tıklayın
3. Sol menüden **"Pages"** seçeneğine tıklayın
4. **"Source"** bölümünden:
   - **"Deploy from a branch"** seçin
   - Branch: **"main"** seçin
   - Folder: **"/ (root)"** seçin
5. **"Save"** butonuna tıklayın
6. Birkaç dakika bekleyin (genelde 1-2 dakika)
7. Sayfayı yenileyin, yeşil bir kutu içinde sitenizin linki görünecek:
   ```
   https://[kullanıcı-adı].github.io/[repo-adı]
   ```

## ✅ Test Etme

1. Canlı linkinizi tarayıcıda açın
2. Tüm sayfaların çalıştığını kontrol edin:
   - Ana sayfa
   - Test Oluştur sayfası
   - Aday Oluştur formu

## 🔄 Güncelleme Yapmak İçin

Her değişiklikten sonra:

**GitHub Desktop ile:**
1. Değişiklikleri yapın
2. GitHub Desktop'ta commit mesajı yazın
3. **"Commit to main"** → **"Push origin"** yapın

**Komut satırı ile:**
```bash
git add .
git commit -m "Güncelleme açıklaması"
git push
```

## 📱 Paylaşım

Canlı linkinizi istediğiniz kişiyle paylaşabilirsiniz. Link herkese açık olacaktır.

---

**Sorun mu yaşıyorsunuz?** GitHub Desktop kullanmanızı öneririm, daha kolaydır! 🚀

