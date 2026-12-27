# Ігротека

Ігри, які запускаються просто в браузері: https://alex-pokydin.github.io/games/

| Гра | Адреса |
| --- | --- |
| Мартин: небо над Чорноморськом | https://alex-pokydin.github.io/games/martyn/ |
| Мартин у VR (Meta Quest 3 і 3S) | https://alex-pokydin.github.io/games/martyn-vr/ |

## Як додати гру

1. Покладіть зібрану гру в окрему папку, наприклад `nova-gra/` з файлом `index.html`. Усі шляхи всередині мають бути відносними.
2. Додайте туди обкладинку `cover.jpg` (1600×900) і плитку `tile.jpg` (640×360).
3. Допишіть запис у `games.json`. Стартова сторінка підхопить його сама.

## Мартин у VR

Відкрийте адресу гри в браузері шолома й натисніть «Увійти у VR». Гра бере звук і голоси з папки `martyn/audio/`, тому обидві папки мають лежати поруч.

## Подяки

«Мартин»: мапа © учасники OpenStreetMap, ліцензія [ODbL](https://www.openstreetmap.org/copyright). Рельєф: Terrain Tiles, дані SRTM (NASA, USGS). Графіка: [three.js](https://threejs.org), ліцензія MIT. Музика та звуки: Suno. Голоси: синтез мовлення Google Gemini. Шрифт Roboto Condensed: ліцензія OFL.
