# Ігротека

Ігри, які запускаються просто в браузері: https://alex-pokydin.github.io/games/

| Гра | Адреса |
| --- | --- |
| Мартин: небо над Чорноморськом | https://alex-pokydin.github.io/games/martyn/ |
| Мартин у VR (Meta Quest 3 і 3S) | https://alex-pokydin.github.io/games/martyn-vr/ |
| Мартин: вільний політ (Meta Quest 3 і 3S, без завдань) | https://alex-pokydin.github.io/games/martyn-free/ |

## Як додати гру

1. Покладіть зібрану гру в окрему папку, наприклад `nova-gra/` з файлом `index.html`. Усі шляхи всередині мають бути відносними.
2. Додайте туди обкладинку `cover.jpg` (1600×900) і плитку `tile.jpg` (640×360).
3. Допишіть запис у `games.json`. Стартова сторінка підхопить його сама.

## Мартин у VR

Відкрийте адресу гри в браузері шолома й натисніть «Увійти у VR». Гра бере звук і голоси з папки `martyn/audio/`, тому обидві папки мають лежати поруч.

## Мартин: вільний політ

Окрема VR-гра без завдань: чотири пори року, десять видів погоди й будь-яка година доби. Будинки, дерева й кольори землі лежать у `martyn-free/data/`, звук і голоси гра бере з `martyn/audio/`.

## Подяки

«Мартин»: мапа © учасники OpenStreetMap, ліцензія [ODbL](https://www.openstreetmap.org/copyright). Рельєф: Terrain Tiles, дані SRTM (NASA, USGS). Графіка: [three.js](https://threejs.org), ліцензія MIT. Музика та звуки: Suno. Голоси: синтез мовлення Google Gemini. Шрифт Roboto Condensed: ліцензія OFL.

«Мартин: вільний політ», додатково. Приватні будинки: [Microsoft Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints), ліцензія [ODbL](https://opendatacommons.org/licenses/odbl/). Дерева: карта висоти крон Meta і World Resources Institute, ліцензія [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), дані перероблено. Кольори землі й моря: містить змінені дані Copernicus Sentinel. Похідні набори з OpenStreetMap і Microsoft (`houses.gz` та мапа в сторінці) доступні на умовах ODbL.
