# ZepDemirci

![Minecraft](https://img.shields.io/badge/Minecraft-1.20%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Paper%20%2F%20Purpur-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

Oyuncuların ellerindeki kasa anahtarlarını ve spawnerları şans/bedel dengesiyle bir üst seviyeye yükseltebildiği demirci eklentisi. ExcellentCrates, WildStacker ve Vault ile uyumlu çalışır.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Anahtar ve Spawner Yükseltme:** Kasa anahtarlarını ve spawnerları belirlenen başarı oranları ve maliyetlerle üst kademeye dönüştürme.
- **Eklenti Entegrasyonları:** ExcellentCrates anahtarları, WildStacker spawnerları ve Vault ekonomisiyle doğrudan uyum.
- **Etkileşimli Demirci GUI:** Ana menü ve yükseltme ekranı üzerinden sade kullanım, ses efektleri ve başarı/başarısızlık geri bildirimleri.
- **Bekleme Süresi (Cooldown):** Yükseltme işlemleri arasında özelleştirilebilir bekleme süresi ve yetki bazlı bypass desteği.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Paper / Purpur 1.20+ | Zorunlu |
| Java 21+ | Zorunlu |
| Vault | Opsiyonel (yükseltme ücretleri için) |
| ExcellentCrates | Opsiyonel (anahtar yükseltme için) |
| WildStacker | Opsiyonel (spawner yükseltme için) |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/yukselt [reload]` | `/upgrade`, `/demirci` | Demirci yükseltme menüsünü açar veya yapılandırmayı yeniler | `demirci.yukselt` / `demirci.admin` |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `demirci.yukselt` | Yükseltme menüsünü açma | Herkes |
| `demirci.admin` | Eklenti yönetim yetkisi (`reload`) | OP |
| `demirci.cooldown.bypass` | Yükseltme bekleme süresini atlama | OP |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
