# 🧠 Memory Spiel

Ein modernes, vollflächig skalierendes Memory-Spiel mit 6 Themes, Multitouch-Zweispielermodus, Canvas-Feuerwerk und Sound-Effekten.

**Online spielen:** https://maglat.github.io/memory-game/

## ✨ Features

- **📐 Responsive Vollbild-Skalierung**: Das Spielfeld berechnet seine Größe live aus dem verfügbaren Platz und füllt jeden Bildschirm optimal – egal ob Smartphone, Tablet oder Desktop, Hoch- oder Querformat.
- **🎮 Einzelspieler-Modus**: Klassisches 4×4-Memory mit Timer, Zügen und Paar-Zähler.
- **👥 Zweispieler-Modus**: Beide Spieler spielen gleichzeitig auf eigenen Brettern – wer zuerst alle 8 Paare findet, gewinnt.
- **👆 Echtes Multitouch**: Pointer Events mit eigenem Zustand pro Spieler. Gleichzeitige Berührungen auf beiden Brettern (und zwei Finger auf einem Brett) werden parallel und ohne Verzögerung verarbeitet.
- **🎨 6 Themes**: Neon, Weltraum, Ozean, Wald, Süßes und Früchte – jeweils mit eigenem Emoji-Set, Hintergrundfarben, Karten-Design und Partikelfarben.
- **🎆 Effekte**: Canvas-Feuerwerk bei jedem Paar, Konfetti-Regen beim Sieg, 3D-Flip-Animation, Deal-Animation beim Start, Shake bei Fehlpaaren und Glow bei Treffern.
- **🔊 Sound**: Synthetische Web-Audio-Effekte (Flip, Treffer, Fehlpaar, Sieg) – per Button stummschaltbar, ohne externe Dateien.
- **💾 Einstellungen**: Theme und Sound werden im Browser gespeichert.

## 🎨 Themes

| Theme | Emojis |
|---|---|
| 🌆 Neon | 🐶 🐱 🦁 🦊 🦄 🦋 🌸 🌙 |
| 🎄 Weihnachten | 🎄 🎅 ⛄ 🎁 🔔 🍪 🦌 🕯️ |
| 🚀 Weltraum | 🚀 🪐 🌕 ⭐ 👽 🛸 ☄️ 🌌 |
| 🌊 Ozean | 🐙 🐠 🐬 🐳 🦈 🐚 🪸 🦀 |
| 🌲 Wald | 🦉 🦌 🐿️ 🦔 🐻 🐺 🍄 🌲 |
| 🍩 Süßes | 🍩 🍪 🧁 🍫 🍬 🍭 🍦 🍓 |
| 🍉 Früchte | 🍎 🍌 🍇 🍒 🍑 🍍 🥝 🍊 |

## 👥 Zweispieler-Modus

- **Hochformat**: Bretter übereinander, Spieler 1 oben um 180° gedreht, Spieler 2 unten normal.
- **Querformat**: Bretter nebeneinander, beide normal ausgerichtet.
- Jeder Spieler hat eigenes Brett, eigenen Timer, eigene Züge und Paare.
- Beide spielen **gleichzeitig** – Multitouch wird pro Spieler getrennt verarbeitet.
- Wer zuerst alle 8 Paare findet, gewinnt. Das Gewinn-Modal zeigt beide Ergebnisse.

## 🕹️ Steuerung

- Karte antippen/klicken zum Aufdecken (oder Enter/Leertaste bei Tastaturfokus)
- **🎮 Solo / 👥 Duo**: Modus wechseln (startet ein neues Spiel)
- **Theme-Auswahl**: Theme wechseln (startet ein neues Spiel mit neuem Emoji-Set)
- **🔊 / 🔇**: Sound an/aus
- **🔄**: Neues Spiel

## 🛠️ Technologie

- Eine einzelne `index.html`, keine Build-Tools, keine externen Assets außer der Inter-Schrift
- CSS Grid + Custom Properties für Skalierung und Themes
- Pointer Events für Maus, Touch und Multitouch
- Canvas 2D für Partikel (DPR-aware, max. 2×)
- Web Audio API für Sound-Effekte

## 📱 Deployment

Die Datei kann überall gehostet werden:
- ✅ GitHub Pages: https://maglat.github.io/memory-game/
- Netlify / Vercel / eigener Webserver
- Direkt im Browser öffnen (offline außer Schrift)

## 📝 License

Dieses Projekt ist kostenlos zur Verfügung gestellt.
