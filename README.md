# SystemForce v1.0.0

Windows 10/11 (64-bit) için kapalı kaynak, tek dosya (`.exe`) sürücü tarama, `winget` paket yönetimi, sistem dosyası onarımı (`SFC` / `DISM`) ve kontrollü disk bakım aracı.

> **Önemli Not:** Bu depo kaynak kod içermez. Resmi dağıtım paketleri yalnızca **Releases** sekmesinde yayımlanır.

## İndirme
1. Sağ veya üst menüdeki **Releases** bölümüne girin.
2. **SystemForce v1.0.0** sürümünden `SystemForce_v1.0.0_win-x64.zip` arşivini indirin.
3. Arşivden `SystemForce.exe`, `BeniOku.txt` ve `LICENSE.txt` dosyalarını çıkarın.

## Bütünlük Doğrulama (SHA-256)
İndirdiğiniz dosyanın değiştirilmediğini kontrol etmek için PowerShell'de şu komutu çalıştırın:

```powershell
Get-FileHash .\SystemForce.exe -Algorithm SHA256
