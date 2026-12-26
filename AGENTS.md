# AGENTS.md — nobrakesyesagents

## Proje Özeti
Godot 4 mobil Hyper-Casual (NoBrakes): Rastgele dikey zigzag yolda otomatik ilerleyen araba.
Sağa basılı tutup kaydırınca sola, sola basılı tutup kaydırınca sağa drift atar.

## Mimari ve Klasör Sınırları
- **Blender Ajanı:** Her zaman yüklü olan Blender skill'ini kullanarak modelleme, export (`.glb`) ve önizleme render işlemlerini yürütür. Sadece `assets/models/` klasörüne yazar.
- **Godot Ajanı:** Sadece `scenes/` ve `scripts/` klasörlerine yazar (`.tscn` ve `.gd`).
- İki ajan birbirinin klasöründeki dosyalara dokunmaz.

## Boyut ve Eksen Sözleşmesi (Interface-First)
- Birim: `1 unit = 1 metre` | Zemin: `Y = 0` | İleri yön: `-Z`
- **Araba (`assets/models/car.glb`):**
  - Boyut: yaklaşık `1.8m (X genişlik) x 1.2m (Y yükseklik) x 3.6m (Z uzunluk)`
  - Pivot noktası: tam merkezde, tekerlerin altında (`Y = 0`)
- **Yol Parçası (`assets/models/road_tile.glb`):**
  - Boyut: `4.0m (X genişlik) x 0.2m (Y kalınlık) x 4.0m (Z uzunluk)`
  - Pivot noktası: merkezde, üst yüzey `Y = 0`

## Godot Kod Standartları
- GDScript 2.0, tip güvenli değişkenler (`var speed: float = 12.0`).
- İsimlendirme: dosya ve fonksiyonlar `snake_case`, düğümler `PascalCase`.
- Görev sonunda mutlaka terminalden `godot --headless --quit` çalıştırıp sıfır hata olduğunu doğrula.