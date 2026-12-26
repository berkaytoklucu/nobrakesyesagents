# NoBrakes — Görev Panosu

Durumlar: `[ ]` Yapılacak | `[?]` Bitti (kullanıcı onayı bekliyor) | `[x]` Onaylandı

## Blender Ajanı (Paralel)
- [ ] B1: Sözleşmeye uygun low-poly spor araba -> `assets/models/car.glb` (1 adet önizleme renderıyla)
- [ ] B2: Sözleşmeye uygun kenarlıklı yol parçası -> `assets/models/road_tile.glb`

## Godot Ajanı (Paralel — önce BoxMesh placeholder ile)
- [ ] G1: `road_tile` boyutunda `BoxMesh` ile rastgele dikey zigzag üreten yol sistemi
- [ ] G2: `car` boyutunda `BoxMesh` ile otomatik ilerleme ve ters yönlü drift/kaydırma kontrolü
- [ ] G3: Metre sayacı, düşme/yanma algılama ve tek tuşla yeniden başlatma
- [ ] G4: B1 ve B2 `[x]` olunca placeholder kutuları `car.glb` ve `road_tile.glb` ile değiştir