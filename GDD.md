# CUBE DROP - Game Design Document

## 1. Konsept & Hook

**Hook:** "Küp düşüyor... Tam isabet mi, yoksa yan mı? Tek parmakla kontrol et, yüksek skor yap!"

**Konsept:** Hızlı tempolu, tek el kontrolüyle küpleri hedefe düşürdüğünüz hyper casual oyun. Her seviyede hareketli veya dönen hedefler var. Zamanlama ve aim becerisi = yüksek skor. "Bir tur daha" hissiyle bağımlılık yaratır.

**Tema:** Minimalist geometrik, neon renkler, karanlık arka plan üzerinde parlak küpler ve hedefler.

---

## 2. Core Mechanics

### 2.1 Temel Oynanış
- **Kontrol:** Tek parmak (dokunmatik) - küp bırakılacak yeri seç
- **Fizik:** Küp yerçekimiyle düşer, hedef üzerine iner
- **Hedef:** Ekranın alt kısmında hareket eden veya dönen hedef platformlar
- **İsabet:** Küp hedef üzerine tam olarak denk gelirse = puan
- **Kaçırma:** Yanlış yere düşerse = oyun biter

### 2.2 Seviye Sistemi
- **Dünya başı:** 10 saniye
- **Seviye artışı:** Hedef küçülür, hareket hızlanır, açılar değişir
- **Milestone:** Her 5 seviyede boss hedef (büyük, ama puan x3)

### 2.3 Scoring
- **Tam isabet (center):** 100 puan + combo bonus
- **Yarı isabet (edge):** 50 puan
- **Combo:** Ardışık isabetlerde x2, x3, x4... multiplier
- **High Score:** Lokal kayıt, leaderboard potential

### 2.4 Power-ups (gelecek evre)
- Slow motion (kısa süreli yavaş düşüş)
- Double drop (aynı anda 2 küp)
- Magnet (küpü hedefe çeker)

---

## 3. Monetization

### 3.1 Rewarded Ads
- Extra life (kaçırdığında 1 şans)
- Combo multipler resetleme
- Skin unlock

### 3.2 IAP
- Ad-free version
- Premium skins pack
- Coin-based cosmetic shop

### 3.3 Gameplay Monetization
- Rewarded video: +1 cube (devam)
- Interstitial: Her 3. ölümden sonra

---

## 4. Technical Stack

### Frontend
- **Framework:** React Native (Expo)
- **3D Engine:** Three.js + React Three Fiber
- **State:** Zustand (basit, hızlı)
- **Animations:** React Native Reanimated

### Backend
- **None (v1):** Tamamen client-side
- **Future:** Firebase Auth + Firestore (leaderboard)

### Platform
- **Target:** Android + iOS
- **Build:** Expo managed → EAS Build

---

## 5. Asset Listesi

### UI Elements
- Main menu background (gradient + grid pattern)
- Play button (glowing, animated)
- Score display (top center)
- Combo indicator (popup animation)
- Game over screen
- High score badge

### 3D Assets
- Cube (player object) - farklı renk/varyant skinler
- Target platform (static, moving, rotating types)
- Background environment (simple grid floor)

### Audio (manifest only)
- Drop sound (whoosh)
- Impact sound (hit)
- Combo chime
- Game over sting
- Background music (looped, upbeat)

---

## 6. UI/UX Flow

```
[Splash] → [Main Menu] → [Gameplay] → [Game Over] → [Main Menu]
                ↓
           [Settings] (sound on/off)
           [High Scores]
```

### Main Menu
- Oyun logosu (merkez üst)
- "TAP TO PLAY" butonu (alt merkez)
- Yüksek skor gösterimi
- Ayarlar butonu (sağ üst)

### Gameplay Ekranı
- Üst: Skor + Combo
- Merkez: Düşen küp (previsualized path)
- Alt: Hareketli hedef platform

### Game Over
- Final skor
- High score comparison
- "Play Again" butonu
- "Share" butonu

---

## 7. Core Loop

```
START → TAP TO DROP → CUBE FALLS → HIT/MISS → SCORE UPDATE
                                                  ↓
                                            COMBO? → YES → MULTIPLIER
                                                  ↓
                                            LEVEL UP? (every 10 drops)
                                                  ↓
                                            KEEP GOING / GAME OVER
                                                  ↓
                                              RESTART
```

**Sprint 1 Hedefi:** MVP - sadece temel düşürme mekanik, basit scoring
