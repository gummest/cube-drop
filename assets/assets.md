# CUBE DROP - Asset Manifest

## MinIO Path
```
s3://assets3d/asset-library/cube-drop/
```

## Storage Policy
- Bu manifest'te listelenen assetler üretilecek
- GLB/GLTF dosyaları MinIO'ya yüklenecek
- GitHub'a GLB commit YOK (sadece bu manifest)
- Meshy API kullanılmayacak

---

## UI Assets (2D)

| Asset | Tip | Açıklama |
|-------|-----|----------|
| `ui/main_menu_bg.png` | PNG 1080x1920 | Ana menü arka plan, neon grid |
| `ui/play_button.png` | PNG 300x100 | Parlak play butonu, glow efekti |
| `ui/game_over_bg.png` | PNG 1080x1920 | Oyun sonu ekranı |
| `ui/combo_popup.png` | PNG 200x200 | Combo gösterge animasyonu |
| `ui/score_label.png` | PNG 150x50 | Skor göstergesi |
| `ui/tap_hint.png` | PNG 200x100 | İlk oyunda "TAP" ipucu |

---

## 3D Assets (Models)

| Asset | Tip | Açıklama | Varyantlar |
|-------|-----|----------|------------|
| `models/cube_player.glb` | GLB | Ana oyuncu küpü | 5 skin (default, gold, neon, crystal, ghost) |
| `models/target_platform_static.glb` | GLB | Sabit hedef platform | - |
| `models/target_platform_horizontal.glb` | GLB | Yatay hareketli hedef | - |
| `models/target_platform_vertical.glb` | GLB | Dikey hareketli hedef | - |
| `models/target_platform_rotating.glb` | GLB | Dönen hedef | - |
| `models/environment_floor.glb` | GLB | Zemin grid | - |
| `models/particle_hit.glb` | GLB | İsabet partikül efekti | - |

---

## Audio Assets (Manifest Only)

| Asset | Tip | Açıklama |
|-------|-----|----------|
| `audio/sfx/drop_whoosh.mp3` | MP3 | Küp düşme sesi |
| `audio/sfx/impact_hit.mp3` | MP3 | İsabet sesi |
| `audio/sfx/combo_chime.mp3` | MP3 | Combo artış sesi |
| `audio/sfx/game_over.mp3` | MP3 | Oyun sonu sesi |
| `audio/music/bgm_main.mp3` | MP3 | Ana menü müzik |
| `audio/music/bgm_gameplay.mp3` | MP3 | Oyun içi müzik |

---

## Font Assets

| Asset | Tip | Açıklama |
|-------|-----|----------|
| `fonts/primary_bold.ttf` | TTF | Skor ve başlıklar |
| `fonts/secondary.ttf` | TTF | Açıklamalar |

---

## Asset Üretim Sırası (Priority Order)

### Sprint 1 (MVP)
1. `models/cube_player.glb` - Ana küp mesh
2. `models/target_platform_static.glb` - İlk hedef
3. `ui/main_menu_bg.png` - Arka plan
4. `ui/play_button.png` - Buton
5. `audio/sfx/drop_whoosh.mp3` - Ses (placeholder)

### Sprint 2
1. Hareketli platform varyantları
2. Skin varyantları (cube_player_gold.glb, vb.)
3. Tüm UI elementleri
4. Müzik loop'ları

### Sprint 3+
1. Particle efektleri
2. Premium skinler
3. Ek ses efektleri

---

## Notlar
- Tüm GLB dosyaları Draco sıkıştırmalı olmalı
- Maksimum texture boyutu: 1024x1024
- Mobile optimize: Batch geometry, LOD yok (küçük scene)
