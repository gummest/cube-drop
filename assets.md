# Cube Drop - Assets List

## 3D Models
- **Cube_Player:** Ana düşen küp (10 renk varyantı)
- **Target_Moving:** Hareketli hedef platform
- **Target_Rotating:** Dönen hedef platform
- **Target_Boss:** Boss seviye büyük hedef
- **Platform_Base:** Oyun alanı zemini
- **Particle_Success:** Başarılı iniş efekti
- **Particle_Fail:** Başarısızlık efekti
- **Confetti_Victory:** Seviye tamamlama konfeti

## Textures/Sprites
- **Cube_Materials:** Neon renk küp yüzeyleri (10 varyant)
- **Target_Glow:** Hedef parlaklık halkası
- **Target_Surface:** Hedef üst yüzey texture
- **Background_Dark:** Koyu minimalist arka plan
- **Background_Grid:** Hafif grid overlay
- **UI_Elements:** Skor, combo, seviye göstergesi
- **Number_Display:** Puan gösterge
- **Combo_Badge:** Combo multiplier badge

## Audio Files
- **SFX_Cube_Drop.wav** - Küp bırakma sesi
- **SFX_Cube_Land_Success.wav** - Başarılı iniş (3 varyant)
- **SFX_Cube_Land_Edge.wav** - Yarı isabet sesi
- **SFX_Cube_Miss.wav** - Kaçırma/game over
- **SFX_Combo_Build.wav** - Combo artışı
- **SFX_Combo_Break.wav** - Combo kaybetme
- **SFX_Level_Up.wav** - Seviye atlama
- **BGM_Minimal.mp3** - Minimalist elektronik track
- **BGM_Intense.mp3** - Hızlanan tempo (ileri seviyeler)

## MinIO Path Plan
```
minio://game-assets/cube-drop/
├── models/
│   ├── cube/
│   ├── targets/
│   ├── platforms/
│   └── effects/
├── textures/
│   ├── cube_materials/
│   ├── target_surfaces/
│   ├── backgrounds/
│   └── ui/
├── audio/
│   ├── sfx/
│   └── music/
└── levels/
    └── level_configs_001-080.json
```

## Asset Specifications
- **Models:** GLB format, simple geometric shapes
- **Textures:** PNG, 256x256 for most assets
- **Audio:** OGG for SFX, MP3 for music
- **Total Budget:** <10MB (includes 80 levels)

## Notes
- Per GDD: Hyper casual, one-finger control
- Minimalist geometric theme with neon colors
- Fast restart design (instant replay)
