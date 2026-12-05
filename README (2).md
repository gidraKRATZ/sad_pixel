<h1 align="center">🎹 Sad Piano</h1>

<p align="center">
  Браузерное пианино с живой визуализацией звука.<br>
  Чистые HTML, CSS и JavaScript, без библиотек.
</p>

<p align="center">
  <a href="https://gidrakratz.github.io/sad-piano/"><img src="https://img.shields.io/badge/▶%20Играть-онлайн-c8975a?style=for-the-badge&labelColor=0b0f12" /></a>
  <img src="https://img.shields.io/badge/HTML-14262c?style=for-the-badge&logo=html5&logoColor=c8975a" />
  <img src="https://img.shields.io/badge/CSS-14262c?style=for-the-badge&logo=css3&logoColor=c8975a" />
  <img src="https://img.shields.io/badge/JavaScript-14262c?style=for-the-badge&logo=javascript&logoColor=c8975a" />
</p>

---

## ✨ Возможности

- 🎹 2 октавы (C4–B5), играть можно мышкой, пальцем и клавиатурой
- 🎛 4 тембра: мягкий, тёплый, яркий, 8-бит
- 🌊 Эхо (реверберация) и регулятор громкости
- 📈 Анимированная визуализация: спектр, волна и частицы
- ⏺ Запись и воспроизведение своей мелодии
- 📱 Работает на телефоне

## ⌨️ Управление

| Ряд | Клавиши |
|---|---|
| Нижний (C4–B4) | `Z S X D C V G B H N J M` |
| Верхний (C5–B5) | `Q 2 W 3 E R 5 T 6 Y 7 U` |

Клавиши работают и с русской раскладкой.

## 🚀 Запуск

Скачай `index.html` и открой в браузере. Больше ничего не нужно.

## 🧠 Как это работает

- Звук синтезируется через **Web Audio API**: два слегка расстроенных осциллятора, фильтр и огибающая громкости.
- Эхо создаётся через `ConvolverNode` с процедурно сгенерированным импульсом.
- Визуализация рисуется на `<canvas>` по данным `AnalyserNode`.

---

<p align="center">Сделано <a href="https://github.com/gidraKRATZ">Sad_Pixell</a></p>
