<img width="1919" height="1079" alt="Ekran görüntüsü 2026-12-04 011111" src="https://github.com/user-attachments/assets/143e00e4-aa1c-415b-a3b9-cf256135d8ae" />
<img width="1919" height="1079" alt="Ekran görüntüsü 2026-12-04 011105" src="https://github.com/user-attachments/assets/f4cbd4af-a250-4809-8c44-0897bdee9c8d" />

# snow-overlay (`itsnowsinside`)

> Windows için %100 saf Rust ile yazılmış ışık hızında, ultra hafif, anti-cheat dostu **144 Hz** masaüstü kar yağışı katmanı. Ben benim bilgisayarım 1920x1080 144Hz için ayarladım, çözünürlük değiştiğinde problem yaşanacağını sanmıyorum. 60FPS'in altında çalışmasın yeterli ayrıca 1920x1080'in altına inmeyin, örneğin 1440x900 veya 1366x768 gibi çözünürlüklerde beklendiği gibi çalışmayabiliyor.
> Özellikle ek ayrı bir uygulama gibi değil de Terminal üzerinden çalışacak şekilde ayarladım, açılan pencereyi kapattığınızda kar yağması da kapanıyor, Taşınabilir (Portable) bir kullanım sunmak istedim.

[![Rust](https://img.shields.io/badge/Dil-%25100_Saf_Rust-orange.svg?style=flat&logo=rust)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows_10%2F11_x64-0078D6.svg?style=flat&logo=windows)](https://github.com/herkunftrlx/snow-overlay)
[![Performance](https://img.shields.io/badge/FPS-144_Hz_Kilitli-brightgreen.svg)](https://github.com/herkunftrlx/snow-overlay)
[![License: MIT](https://img.shields.io/badge/Lisans-MIT-blue.svg)](LICENSE)

`snow-overlay`, Windows masaüstünüze yumuşak, dinlendirici ve sinematik bir kar yağışı getirir. Odak çalmadan veya fare tıklamalarını engellemeden tüm pencerelerin (IDE'ler, tarayıcılar ve Rocket League gibi çerçevesiz tam ekran oyunlar dâhil) üzerinde süzülür.

---

## Özellikler

- ** %100 Tıklama Geçiren (`WS_EX_TRANSPARENT`):** Fare tıklamaları ve klavye tuşları doğrudan alttaki pencereye geçer. Sıfır giriş gecikmesi, sıfır fare engeli.
- ** Anti-Cheat Dostu:** Sıfır DLL enjeksiyonu, sıfır Direct3D/Vulkan kancalaması (hook), sıfır süreç belleği müdahalesi. Oyunlardan tamamen bağımsızdır ve yalnızca Windows Masaüstü Pencere Yöneticisi (DWM) içinde çalışır.
- ** 144 Hz E-Spor Akıcılığı:** Yüksek hassasiyetli `timeBeginPeriod(1)` 1 ms sistem zamanlayıcısı ve delta-time tabanlı kesintisiz alt-piksel fiziğiyle akıcı çizim sunar.
- ** Ultra Hafif:**
  - İkili boyut: **~145 KB**
  - RAM kullanımı: **~10 MB**
  - CPU kullanımı: **<%0.1**
- ** Ekranda Gerçek Zamanlı FPS Sayacı:** Sağ üst köşede açılıp kapatılabilen net, yeşil FPS göstergesi sunar.
- ** Çoklu Monitör Desteği:** Tek kısayolla Birincil Monitör (**144 Hz** kilidi) ile tüm sanal masaüstü (çift ekran) arasında anında geçiş yapabilirsiniz.
- ** Doğal Rüzgâr Salınımı:** Gerçekçi derinlik katmanları, farklı düşüş hızları ve yumuşak sinüs dalgası yatay salınım.

---

## Genel Kısayollar

| Kısayol | İşlem |
|---|---|
| `Ctrl + Alt + S` | **Kar Yağışını Duraklat / Devam Ettir** |
| `Ctrl + Alt + F` | **FPS Sayacını Göster / Gizle** |
| `Ctrl + Alt + M` | **Monitör Modunu Değiştir** (Birincil 144 Hz ↔ Tüm Ekranlar) |
| `Ctrl + Alt + Q` | Uygulamadan **Çıkış** |

*(Konsol penceresinden temiz çıkış için `Ctrl + C` de kullanabilirsiniz).*

---

## Derleme ve Çalıştırma

### Seçenek 1: Taşınabilir İkili (Portable)
[**Releases**](https://github.com/herkunftrlx/snow-overlay/releases) sayfasından güncel `snow-overlay.exe` (veya `snow-overlay-windows-x64.zip`) dosyasını indirin ve doğrudan çalıştırın.

### Seçenek 2: Kaynak Koddan Derleme

Gereksinimler: [Rust](https://rustup.rs/) ve Windows 10 / 11

```powershell
# Depoyu klonlayın
git clone https://github.com/herkunftrlx/snow-overlay.git
cd snow-overlay

# Optimize edilmiş sürümü derleyin
cargo build --release

# Doğrudan çalıştırın
.\target\release\snow-overlay.exe
```

İsterseniz kısayoldan `run_snow.bat` dosyasına çift tıklayarak da başlatabilirsiniz.

---

## Oyun Notları (Rocket League, Apex vb.)

Kar yağışını oyunların üzerinde görebilmek için:
- Oyununuzun görüntü modunu **Borderless Windowed (Çerçevesiz Tam Ekran / Pencereli Tam Ekran)** olarak ayarlayın.
- Özel Tam Ekran (*Exclusive Fullscreen*) modunda Windows, DWM masaüstü birleştirmesini devre dışı bırakır; Borderless Windowed modu ise saydam kar katmanının doğrudan oyunun üzerine çizilmesini sağlar.

---

## Doğrulama (SHA-256 ve Derleme Kanıtı)

Her resmi Windows sürüm ikilisi, doğrudan bu deponun kaynak kodundan GitHub Actions (`windows-latest`) üzerinde derlenir; `SHA256SUMS.txt` dosyası ve kriptografik **GitHub Build Provenance Attestation** ile yayımlanır:

```powershell
# SHA256SUMS.txt veya GitHub Release tablosundaki değerle karşılaştırın
Get-FileHash .\snow-overlay.exe -Algorithm SHA256

# İsteğe bağlı: İkili dosyanın bu GitHub deposundan derlendiğini kriptografik olarak doğrulayın
gh attestation verify .\snow-overlay.exe --repo herkunftrlx/snow-overlay
```

---

## Lisans

[MIT Lisansı](LICENSE) altında lisanslanmıştır.
