# CUBE DROP - Developer Handoff

## Proje Durumu
- **Proje:** CUBE DROP
- **Konum:** `/data/workspace/games/cube-drop/`
- **GDD:** `./GDD.md` ✅
- **Asset Manifest:** `./assets/assets.md` ✅
- **GitHub Repo:** `gummest/cube-drop` (henüz push edilmedi - credential gerekli)

## Sprint 1 Görevi: React Native MVP

### Hedef
Temel mekanik: küp düşürme, hedef isabet, scoring

### Yapılacaklar

1. **Expo Projesi Kur**
   ```bash
   cd /data/workspace/games/cube-drop
   npx create-expo-app@latest CubeDrop --template blank
   cd CubeDrop
   ```

2. **Bağımlılıklar**
   - `@react-three/fiber` - 3D rendering
   - `@react-three/drei` - Three.js helpers
   - `three` - 3D engine
   - `zustand` - state management
   - `react-native-reanimated` - animasyonlar

3. **Temel Ekranlar**
   - MainMenuScreen - logo, play button, high score
   - GameScreen - 3D sahne, scoring UI
   - GameOverScreen - final score, restart

4. **3D Sahne (GameScreen)**
   - Kamera: top-down, hafif açı
   - Cube: player kontrollü, tap-to-drop
   - Target: alt kısımda hareketli platform
   - Floor: grid zemin

5. **Kontrol**
   - Touch pozisyonuna göre cube x pozisyonu belirle
   - Tap = cube düşmeye başlar
   - Yerçekimi simulation

6. **Collision/Scoring**
   - Basit AABB collision
   - Center hit = 100p, edge = 50p
   - Combo multiplier

### Referans GDD
Detaylı mechanic'ler için `./GDD.md` dosyasını oku.

### Önemli Notlar
- GLB dosyaları henüz yok, placeholder mesh kullan
- Ses dosyaları yok, placeholder kullan veya sessiz
- High score: AsyncStorage ile local kayıt
