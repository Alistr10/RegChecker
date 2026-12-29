# Reg Checker

**Check a `.reg` file before you apply it.** Reg Checker shows what the settings in the file do, warns you about risky ones, and lets you apply only what you choose, with an automatic backup.

**[⬇ Download RegChecker.exe](https://github.com/Alistr10/RegChecker/releases/latest/download/RegChecker.exe)** · English / Türkçe · Windows 10 and 11 · Portable, no installation

🇹🇷 [Türkçe açıklama aşağıda](#türkçe)

![Reg Checker](images/screenshot-en.png)

## Why?

`.reg` files are shared everywhere, and a double-click changes your registry without telling you what changes. Some of them turn off protection, some do nothing on your version of Windows, and a few can stop Windows from starting.

## What it does

- **Explains settings** in plain language and compares them with the current values on your PC.
- **Gives advice** for every setting, from "No issue found" to "Blocked".
- **Shows which Windows it is for**: 10, 11 or both, where this is known.
- **Applies only what you select.** Your current settings are backed up first, and **Restore** brings them back.
- **Blocks known settings that can stop Windows from starting**; they cannot be selected.
- **Spots registry exports from another PC**, which usually should not be applied.
- Saves your selection as a new `.reg` file and creates an HTML report.
- Light and dark theme.

## How to use it

1. Open `RegChecker.exe` and drop `.reg` files or a folder on the window.
2. Read the advice and tick the settings you want.
3. Click **Apply selected**. If you change your mind, click **Restore**.

Checking changes nothing. The registry is changed only when you confirm **Apply selected** or **Restore**.

## What the advice means

![What the advice means](images/advice-en.png)

## Good to know

- This is a first screening. It does not replace a virus scan, and "No issue found" does not prove that a file is safe.
- The program is not digitally signed, so Windows SmartScreen may show a warning when you first open it. Download it only from this page.
- Administrator approval is requested only when a setting needs it.
- Backups and reports are saved in `Documents\Reg Checker`.
- Found a mistake or a wrong translation? Please write in [Issues](https://github.com/Alistr10/RegChecker/issues).

---

# Türkçe

**Bir `.reg` dosyasını uygulamadan önce denetleyin.** Reg Checker dosyadaki ayarların ne yaptığını gösterir, riskli olanlarda uyarır ve yalnızca seçtiklerinizi, önce yedek alarak uygular.

**[⬇ RegChecker.exe indir](https://github.com/Alistr10/RegChecker/releases/latest/download/RegChecker.exe)** · Türkçe / İngilizce · Windows 10 ve 11 · Kurulum gerektirmez

![Reg Checker](images/screenshot-tr.png)

## Ne yapar?

- **Ayarları sade bir dille açıklar** ve bilgisayarınızdaki şimdiki değerlerle karşılaştırır.
- **Her ayar için tavsiye verir:** "Sakınca görülmedi"den "Yasaklı"ya kadar.
- **Hangi Windows için olduğunu gösterir:** 10, 11 ya da ikisi (biliniyorsa).
- **Yalnızca seçtiklerinizi uygular.** Önce şimdiki ayarların yedeğini alır; **Geri yükle** ile eski hâline dönersiniz.
- **Windows'u açılmaz hâle getirebilecek bilinen ayarları engeller;** bunlar seçilemez.
- **Başka bir bilgisayardan alınmış kayıtları fark eder;** bunlar genellikle uygulanmamalıdır.
- Seçtiklerinizi yeni bir `.reg` dosyası olarak kaydeder, HTML raporu hazırlar.
- Açık ve koyu tema.

## Nasıl kullanılır?

1. `RegChecker.exe`'yi açın, `.reg` dosyalarını ya da klasörü pencereye bırakın.
2. Tavsiyelere bakın, istediğiniz ayarları işaretleyin.
3. **Seçilenleri uygula** düğmesine basın. Vazgeçerseniz **Geri yükle** yeterli.

Denetim hiçbir şeyi değiştirmez. Kayıt defteri yalnızca siz **Seçilenleri uygula** ya da **Geri yükle** işlemini onaylayınca değişir.

## Tavsiyelerin anlamı

![Tavsiyelerin anlamı](images/advice-tr.png)

## Bilmeniz gerekenler

- Bu bir ön elemedir. Virüs taramasının yerini tutmaz; "Sakınca görülmedi" sonucu dosyanın güvenli olduğunu kanıtlamaz.
- Program dijital olarak imzalı değildir; ilk açılışta Windows SmartScreen uyarı gösterebilir. Yalnızca bu sayfadan indirin.
- Yönetici onayı yalnızca ayar gerektirdiğinde istenir.
- Yedekler ve raporlar `Belgeler\Reg Checker` klasörüne kaydedilir.
- Eski adı **Reg Denetle** idi. O sürümle alınan yedekler **Geri yükle** listesinde görünür.
- Hata ya da öneri için [Issues](https://github.com/Alistr10/RegChecker/issues) bölümüne yazabilirsiniz.

Reg Checker, [Windows Araçları](https://github.com/Alistr10/WindowsAraclari) programının içinde de gelir.

---

© 2026 @byAlinka · [License / Kullanım koşulları](LICENSE.txt)
