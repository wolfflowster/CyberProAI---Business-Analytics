# Страница «Player Profile» — источники данных и инструкция по подключению

Рабочий справочник для 5-й страницы «Player Profile & Performance History» дашборда команды (`Lowland.pbip`).
Здесь записано, какие дополнительные файлы нужны странице, куда их положить и как подключить,
чтобы любой участник мог обновить или пересобрать дашборд из версии на GitHub.

Статус: в работе (начат 01.12.2026). Дополняется по ходу работы.

---

## 1. Откуда берём данные

- Репозиторий: https://github.com/wolfflowster/CyberProAI---Business-Analytics
- Папка проекта: `Lowland-Athletic-FC-Football-Recruitment-Analytics/`
- Папка дашборда: `Lowland-Athletic-FC-Football-Recruitment-Analytics/Lowland_PowerBI_Design_v3/`
- Использованная версия: коммит `e0700c2` (01.12.2026).
- **Имена файлов оставляем точно как на GitHub**, чтобы дашборд можно было обновить из нового скачивания с GitHub.

## 2. Структура папок

Дашборд читает все CSV из одной папки: параметр Power Query `DataFolder` = папка `Data`.

```
Lowland_PowerBI_Design_v3/
├── Lowland.pbip                 ← этот файл открываем в Power BI Desktop
├── Lowland.Report/              ← страницы и визуалы
├── Lowland.SemanticModel/       ← таблицы, связи, меры
└── Data/                        ← DataFolder
    ├── 18 файлов дашборда (Players.csv, Historical.csv, Scouting.csv, ...)   ← из папки Data/ на GitHub
    ├── Player_Performance/      ← копия папки PowerBI_Data/Player_Performance/ с GitHub
    │   ├── all_position_season_performance.csv
    │   ├── output_value_known_age.csv
    │   └── latest_valuation_snapshot.csv
    └── Source/                  ← файлы из корня проекта на GitHub
        ├── player_valuations_2020_onward.csv
        ├── appearances_2022_onward.csv
        └── players.csv
```

Зачем подпапки: на GitHub `players.csv` (исходный справочник игроков Transfermarkt, корень проекта) и
`Data/Players.csv` (справочник дашборда, 4 колонки) — **два разных файла** в разных папках. Windows не различает
большие и маленькие буквы в именах, поэтому в одной папке второй файл заменил бы первый и модель сломалась бы.
Подпапки сохраняют оба файла и точные имена с GitHub.

## 3. Дополнительные файлы для страницы игрока

Рекомендованы командой (Елена, 01.12.2026). Все связываются со справочником дашборда `Players` по `player_id`.

| Файл | Путь на GitHub | Путь у нас (внутри Data) | Строк | Что даёт |
|---|---|---|---|---|
| `all_position_season_performance.csv` | `PowerBI_Data/Player_Performance/` | `Player_Performance\` | 31 089 | Все сезоны игроков всех позиций без порога минут: голы, передачи, минуты, матчи, возраст, Goals / Assists / Goal Contributions per 90 |
| `output_value_known_age.csv` | `PowerBI_Data/Player_Performance/` | `Player_Performance\` | 14 357 | Сезонная результативность с сопоставленной исторической стоимостью |
| `latest_valuation_snapshot.csv` | `PowerBI_Data/Player_Performance/` | `Player_Performance\` | 35 849 | Последняя доступная оценка стоимости игрока |
| `player_valuations_2020_onward.csv` | корень проекта | `Source\` | 336 011 | Полная история рыночной стоимости с 2020 года (строка = одна оценка) |
| `appearances_2022_onward.csv` | корень проекта | `Source\` | 591 247 | Статистика отдельных матчей с 2022 года (большой файл, 47 МБ) |
| `players.csv` | корень проекта | `Source\` | 50 149 | Исходный справочник игроков Transfermarkt (в модели уже есть `Players`) |

Проверено 01.12.2026: все шесть файлов совпадают с GitHub байт в байт (контрольная сумма SHA-1), заглушек Git LFS нет.

Уже есть в дашборде (скачивать не нужно): `Players.csv` — справочник для фильтрации,
`Historical.csv` — сезоны игроков с 900+ минутами и одной стоимостью на сезон.

Подключать к модели все файлы не обязательно. Какие подключены — в разделе 5.

## 4. Как скачать файлы (по шагам)

1. Открыть репозиторий на GitHub → зелёная кнопка **Code → Download ZIP** → распаковать архив.
2. Скопировать папку `Lowland_PowerBI_Design_v3` к себе на компьютер.
3. Внутри её папки `Data` создать две подпапки: `Player_Performance` и `Source`.
4. Скопировать три файла из `PowerBI_Data/Player_Performance/` (таблица в разделе 3) в `Data\Player_Performance\`.
5. Скопировать `player_valuations_2020_onward.csv`, `appearances_2022_onward.csv`, `players.csv`
   из корня проекта в `Data\Source\`.
6. Файлы не переименовывать.

## 5. Как подключить к модели

1. Открыть `Lowland.pbip` в Power BI Desktop.
2. **Home → Transform data → Manage Parameters** → в параметре `DataFolder` указать полный путь к своей папке `Data`
   (например, `C:\Users\<имя>\...\Lowland_PowerBI_Design_v3\Data`). Подпапки находятся от этого пути автоматически.
3. **Close & Apply**, затем **Home → Refresh**, затем **Сохранить**.

Важно: данные не хранятся в Git (кэш `.pbi/` исключён в `.gitignore`). После первого открытия отчёт пустой,
пока не нажать **Refresh** — это нормально.

### Таблицы, подключённые для страницы игрока
Подключены 01.12.2026. Все шесть связаны с `Players[player_id]`: многие к одному, фильтр в одну сторону (от `Players`).

| Таблица в модели | Файл | Строк | Что в ней |
|---|---|---|---|
| `SeasonPerformance` | `Player_Performance\all_position_season_performance.csv` | 31 089 | Все сезоны игроков, все позиции, без порога по минутам |
| `OutputValue` | `Player_Performance\output_value_known_age.csv` | 14 357 | Сезон + стоимость игрока на тот момент |
| `LatestValuation` | `Player_Performance\latest_valuation_snapshot.csv` | 35 849 | Последняя оценка стоимости (одна строка на игрока) |
| `ValueHistory` | `Source\player_valuations_2020_onward.csv` | 336 011 | Вся история оценок стоимости с 2020 года |
| `Appearances` | `Source\appearances_2022_onward.csv` | 591 247 | Матчи с 2022 года: голы, передачи, минуты, карточки |
| `PlayerDetails` | `Source\players.csv` | 50 149 | Анкета: рост, нога, гражданство, контракт, фото |

Как устроен запрос (для всех одинаково, стиль как у остальных таблиц команды):
```
Source = Csv.Document(File.Contents(DataFolder & "\Player_Performance\<файл>.csv"), [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv])
Headers = Table.PromoteHeaders(Source, [PromoteAllScalars=true])
Typed = Table.TransformColumnTypes(Headers, {...}, "en-US")
```
Проверка после подключения: число строк совпадает с файлами; все `player_id` есть в `Players`;
старые таблицы и меры не изменились (Historical 14 357, Scouting 11 695, Candidates 15, Transfer Budget 25).

## 6. Журнал изменений
- 01.12.2026 — дашборд скопирован с GitHub (коммит `e0700c2`); параметр `DataFolder` указывает на локальную папку `Data`.
- 01.12.2026 — шесть файлов-источников скачаны в `Data\Player_Performance\` и `Data\Source\`, сверены с GitHub.
- 01.12.2026 — шесть таблиц подключены к модели и связаны с `Players` (раздел 5).
- 01.12.2026 — для страницы 5: связь `PlayerDetails` ↔ `Players` сделана «один к одному», фильтр в обе стороны (выбор игрока на странице 5 фильтрует все таблицы игрока; страницы 1–4 не затронуты). Добавлены вычисляемые столбцы `PlayerDetails[Player_Label]` («Имя · Клуб», т.к. 135 имён повторяются) и `SeasonPerformance[Season_Label]` («2024/25»), меры в папке `Player Profile` (префикс `PP`).
- 01.12.2026 — добавлена страница `5 | Player Profile & Performance History` (папка отчёта `page5`). Файлы страниц 1–4 не изменены (сверено по контрольной сумме).
- 01.12.2026 — страница 5 доработана: пустое состояние без выбранного игрока; стоимость в €M или €K по каждому игроку (`PP Value Divisor`); профиль одним блоком (таблица `ProfileRows`); линия и точка пика на истории стоимости.
- 01.12.2026 — радар «игрок против медианы позиции» (визуал Radar Chart от Microsoft из AppSource, таблица `RadarAxes`, меры `PP Radar Player` / `PP Radar Median`): перцентили 0–100 среди игроков той же позиции (sub_position) в последнем сезоне игрока; голы и передачи за 90 минут — среди игроков с 900+ минут; стоимость — по `OutputValue`. Медиана = 50 по всем осям.
- 01.12.2026 — по замечаниям Елены: клуб в списке выбора и в профиле берётся из одного источника — клуб на дату последней оценки (`latest_valuation_snapshot.csv`). Клуб из `players.csv` (current_club_name) показывается строкой «Registered club», только если это другой клуб (аренда или более поздний переход). Причина расхождения: 5 438 из 15 341 игроков страницы — у 2 882 разное написание того же клуба, у 2 556 действительно разные клубы.
- 01.12.2026 — KPI: «Latest recorded market value» (последняя доступная оценка, не цена на сегодня), добавлены Total minutes, убран Peak value; история стоимости — прямые отрезки между датами оценок.
- 02.12.2026 — возраст в профиле игрока (страница 5) считается на дату отсечки данных 12.06.2026 (последняя оценка в датасете), как `Candidates[Age]` и вся аналитика команды; раньше считался на сегодня и расходился у 8 из 15 кандидатов.
- 02.12.2026 — переходы Drill through со страниц 1, 2 и 4 на скрытую страницу «Player Profile (drill-through)» (поле `Players[name]`); обычная страница 5 осталась со слайсером.
