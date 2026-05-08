# ホタルあわせ — Hotaru-Awase / Firefly Sync

**ライブ:** https://pndshch.github.io/hotaru-awase/

100ぴき の ホタル が、 さいしょ は ばらばら に ひかっている。
「つなぐ」 を おすと、 たがいに ちょっと だけ あいず を みせ あって、
30びょう くらい で **ぜんぶ おなじ あいず** で ひかりだす。
リーダー は いない。 ぜんいん が "となり に そろえる" だけ で 自然に そろう。

100 fireflies start blinking out of sync. Press **Connect** and they nudge
each other gradually into a single common rhythm — no leader. This is
the **Kuramoto coupled-oscillator model** (1975) and it is what real
*Pteroptyx* fireflies in Thailand actually do, what your heart's 10 000
pacemaker cells do, and what an audience does at the end of a concert.

For ages 5–9. Bilingual JP/EN. Single HTML file, no libraries, no
network, no microphone, no camera. All computation in the browser.

## 3 modes (same physics, different costume)
- 🌳 **ホタル / Fireflies** — 100–1000 glowing dots over a forest at night
- 🎵 **メトロノーム / Metronomes** — 8–16 pendulums on a wobbling board (the famous Ikeguchi-lab demo)
- ❤️ **しんぞう / Heart cells** — grid of pacemaker cells

## Math (under the hood)
```
dφᵢ/dt = ωᵢ + (K/N) Σⱼ sin(φⱼ − φᵢ)
```
Yoshiki Kuramoto, 1975. Sync emerges as a phase transition for K above a
critical Kc ≈ 2σ × 2π. The order parameter `r = |Σ exp(iφⱼ)| / N` is
shown live as the "そろい度" (sync %) bar.

Pinda Lab.
