# ReeferDesk — пульт рефрижератора для ETS2 и ATS
# ReeferDesk — a reefer unit panel for ETS2 and ATS

**[Русский](#русский) · [English](#english)**

---

## Русский

**Почувствуйте себя водителем рефрижератора.** ReeferDesk превращает прицеп-рефрижератор в живую холодильную установку. Вы сами включаете агрегат, выставляете температуру под груз, выбираете режим работы и заправляете бак агрегата. Плагин следит, чтобы груз доехал не испорченным. Забыли включить агрегат — повезёте брак.

Плагин для **одиночной игры** в **Euro Truck Simulator 2** и **American Truck Simulator**. Работает в Windows (64 бит) и на Steam Deck через Proton. Версия **1.4.4** — общий номер с плагином [DriverDesk](https://github.com/aleksandrstaryi/driverdesk), чтобы версии не путались.

> Это не мод `.scs`, а плагин `.dll`. Его нельзя положить в Мастерскую Steam — только скачать здесь.

**Что нового в 1.4.4:** пульт работает с модом освещения Snowy Moon (и другими модами, которые кладут свой `dxgi.dll` в папку игры: ReShade, OptiScaler) — раньше окна плагина с ними не появлялись.

### Что умеет

- **Агрегат:** включение и выключение, заданная температура (уставка) от −30 до +30 °C, два режима — **ПОСТОЯННЫЙ** и **СТАРТ-СТОП** (подробно — ниже).
- **Температура кузова считается по-настоящему:** кузов обменивается теплом с улицей, груз внутри замедляет нагрев и охлаждение, агрегат охлаждает или греет с реальной мощностью. Чем холоднее кузов, тем медленнее агрегат охлаждает дальше.
- **Температура за бортом — из самой игры,** та же, что рассчитывает игра (и сезонные моды погоды тоже на неё влияют). Подробности — в разделе «Температура за бортом».
- **Профили рефгрузов:** плагин знает допустимый диапазон для рефгрузов ETS2 и ATS и подсказывает уставку. Замороженные грузы — ровно −25 °C. Для «строгих» грузов (заморозка, узкий диапазон ≤ 2 °C, вакцины) пульт советует режим ПОСТОЯННЫЙ — это совет, не запрет.
- **Оценка рейса:** выход за диапазон груза копится в °C·минутах. Итог — «в норме», «небольшое отклонение», «груз повреждён» или «груз испорчен».
- **Свой бак агрегата на 240 литров.** Заправка — на АЗС, **деньги списываются со счёта в игре** по цене топлива на этой заправке.
- **Шкала на дисплее:** зелёная зона — диапазон груза, белая риска — уставка, точка — где сейчас кузов.
- **Мини-окно** с температурой кузова в виде прибора (поверх игры, пока едете).
- **Предупреждения** поверх игры: температура вне диапазона и снова в норме, осталось 20 л топлива, топливо кончилось, агрегат выключен при загруженном грузе, «тягач заправляется — можно заправить агрегат».
- **Градусы как в игре:** если в настройках игры выбран Фаренгейт, пульт, мини-окно и температура груза показываются в °F, иначе в °C.
- **Касания экрана** на Steam Deck.
- **Связь со звуковым модом рефрижератора:** звук пуска, работы и остановки агрегата совпадает с тем, что показывает пульт (подробно — ниже).
- **Уживается с DriverDesk:** окна двух плагинов не мешают друг другу, мини-окна открываются вместе, дата для погоды берётся из календаря DriverDesk. **Вместе они работают, только если у ReeferDesk и DriverDesk одинаковая версия** (например, обе 1.4.3). Обновляйте оба плагина сразу.
- **13 языков:** английский, русский, немецкий, французский, испанский, итальянский, польский, португальский, турецкий, чешский, нидерландский, румынский, венгерский. Язык выбирается сам по языку системы (на Steam Deck — по языку SteamOS); другой язык можно поставить в `ReeferDesk.ini`. Если языка системы нет в списке — английский.

### Установка

1. Закройте игру.
2. Положите `ReeferDesk.dll` в папку плагинов игры (папки `plugins` может не быть — создайте её):
   - ETS2: `...\steamapps\common\Euro Truck Simulator 2\bin\win_x64\plugins\`
   - ATS: `...\steamapps\common\American Truck Simulator\bin\win_x64\plugins\`
   - Steam Deck: `/home/deck/.local/share/Steam/steamapps/common/<игра>/bin/win_x64/plugins/`
3. **Steam Deck / Linux:** плагин — это файл Windows, поэтому игру нужно запускать через Proton: Steam → игра → Свойства → Совместимость → «Принудительно использовать Proton». В родной Linux-версии игры плагин не загрузится.
4. При запуске игра спросит про «расширенные возможности SDK» (плагины) — нажмите **OK**.
5. **Настройте клавиши в игре** (Настройки → Управление), иначе пульт будет мешать игре:
   - **F5:** снимите с действия «Навигация: отдалить» — иначе вместе с пультом будет отдаляться карта навигатора.
   - **«Мигнуть дальним светом»:** поставьте на клавишу **«-» (минус основной клавиатуры, не цифровой)**. Обычно там стоит J. Это нужно для звукового мода, а заодно освобождает J — на ней теперь агрегат (см. «Звуковой мод»).
6. Запустите игру, прицепите прицеп-рефрижератор и нажмите **F5**.

### Клавиши

| Клавиша | Что делает |
|---|---|
| `F5` | открыть пульт; при открытом — следующая кнопка пульта |
| `Num +` / `Num −` (цифровая клавиатура) или стрелки `→` / `←` | изменить выбранное: включить/выключить, температура выше/ниже, режим, заправить. Удержание на температуре — быстрее |
| `Ctrl+F5` | закрыть пульт |
| `F9` | мини-окно с температурой кузова (с DriverDesk — вместе с его мини-окном тахографа) |
| `J` | включить / выключить агрегат без пульта (работает со звуковым модом, см. ниже); на экране появится «Агрегат: ВКЛ» или «Агрегат: ВЫКЛ» |

**Управление — только на стоянке.** На ходу пульт открывается, но изменить ничего нельзя: как в жизни, настройки меняют стоя.

**Steam Deck, касания:** коснитесь кнопки пульта — она выберется. Коснитесь выбранной кнопки ещё раз: левая половина — «−», правая — «+» (на выбранной кнопке они нарисованы). Удержание на температуре меняет её быстрее. Крестик справа вверху закрывает пульт. Чтобы открыть пульт, назначьте в раскладке Steam Input на свободную кнопку клавишу F5 (и, по желанию, F9 для мини-окна и J для агрегата).

### Пульт

- **Пульт работает только с прицепом-рефрижератором** (с холодильной установкой). Без прицепа пульт пишет «Прицеп не прицеплен», с любым другим прицепом — тентом, цистерной, **изотермом** (утеплённый кузов без установки) — «У этого прицепа нет холодильной установки».
- **Отцепили реф** — через 5 секунд пульт пишет «Прицеп не прицеплен». Отцепленный прицеп стоит «как есть»: агрегат не работает, топливо не тратится, температура кузова не меняется. Прицепили снова — всё продолжается с того же места.
- **Дисплей** (слева): температура кузова, уставка, режим, что делает агрегат (ПУСК ДВИГАТЕЛЯ, ОХЛАЖДЕНИЕ, НАГРЕВ, ПОДДЕРЖАНИЕ, СТАРТ-СТОП: ОЖИДАНИЕ, НЕТ ТОПЛИВА, АГРЕГАТ ВЫКЛЮЧЕН), лампа двигателя и шкала диапазона груза.
- **Цвет температуры кузова:** зелёный — всё в порядке; жёлтый — кузов отошёл от уставки больше чем на 2 °C; красный — температура вне диапазона груза или агрегат без топлива.
- **Справа:** топливо агрегата (литры и на сколько часов хватит), сколько заправлено в этом месяце и за какие деньги, груз и его допустимая температура.
- **Кнопки:** Агрегат, Температура, Режим, Заправка.
- **Нижняя строка:** в рейсе — «в норме» или «вне диапазона на … °C» и оценка рейса; без рейса — итог прошлого рейса.

### Режимы работы

**ПОСТОЯННЫЙ.** Двигатель агрегата работает всё время и держит уставку ровно. Расход топлива больше: полного бака хватает примерно на **84 игровых часа**.

**СТАРТ-СТОП** (как Cycle-Sentry у Thermo King). Экономичный режим: полного бака хватает примерно на **132 игровых часа**.

1. Агрегат выводит кузов на уставку.
2. Когда температура пришла точно на уставку и двигатель отработал не меньше нескольких минут, агрегат **глушится** — на дисплее «СТАРТ-СТОП: ОЖИДАНИЕ».
3. Пока двигатель стоит, кузов **сам уходит к температуре за бортом**: летом греется, зимой остывает. Чем больше разница между уставкой и улицей, тем быстрее он уходит.
4. Когда кузов отошёл от уставки примерно на **1,5 °C**, агрегат снова запускается и быстро возвращает температуру. Плагин рассчитывает пуск заранее, чтобы за время пуска кузов не ушёл дальше 1,5 °C.
5. Цикл повторяется.

Как быстро всё происходит (при настройках по умолчанию, время реальное):

- **Пауза между пусками** обычно длится несколько минут. При большой разнице с улицей (например, +2 °C в кузове и +30 °C снаружи) кузов уходит быстро, и агрегат запускается чаще. Если на улице почти столько же, сколько задано, агрегат может стоять очень долго — ему просто нечего догонять.
- **Пустой кузов** уходит от уставки быстрее, **загруженный** — примерно в полтора раза медленнее: груз держит холод.
- **Работа после пуска:** около минуты — вернуть 1,5 °C агрегат успевает быстро (не медленнее 0,5 °C за минуту работы агрегата).
- **Если агрегат выключен совсем,** кузов постепенно сравнивается с температурой за бортом.

Для строгих грузов (заморозка −25 °C, грузы с узким диапазоном, вакцины) качание ±1,5 °C в СТАРТ-СТОП может выводить температуру за границу. Поэтому пульт советует для них ПОСТОЯННЫЙ режим. Переключить всё равно можно.

### Как идёт время

- По умолчанию агрегат живёт по **реальным минутам, ускоренным в 8 раз** (`clock = real`, `speed = 8` в `ReeferDesk.ini`). Так охлаждение и циклы старт-стопа видно, пока вы едете, а не за игровые часы: пустой кузов охлаждается от 0 до −30 °C примерно за 5 реальных минут.
- **Пауза игры** — агрегат тоже стоит.
- **Сон и паром** — плагин досчитывает работу агрегата за пропущенное игровое время: кузов остывает или греется, топливо тратится.
- **Топливо** тратится по **игровому времени** — и в дороге, и во сне, и на пароме: 240 л = ~84 игровых часа в ПОСТОЯННОМ, ~132 игровых часа в СТАРТ-СТОП (в игре это примерно 3,5 и 5,5 игровых суток). Пока агрегат включён, топливо идёт и в паузе СТАРТ-СТОП; выключенный агрегат топливо не тратит.
- Можно перевести агрегат на игровое время: `clock = game`.

### Температура за бортом

Температура за бортом показана в заголовке пульта. Плагин **читает её из памяти игры раз в секунду** — это та температура, которую игра сама рассчитывает по климату местности, времени суток и погоде (ясно или непогода). Сезонные моды погоды меняют именно её, поэтому зимой с такими модами на пульте будут честные минусы.

**Цифра на пульте может отличаться от той, что вы видите в игре, — до 5 °C.** Это нормально и на работу агрегата почти не влияет. Почему так:

- Плагин берёт значение из расчёта, которым игра заполняет **придорожные табло погоды**. Игра считает его для климатической зоны местности, а в разных зонах есть свои поправки: в горах и на севере холоднее (до −5…−10 °C), в пустынях теплее (+2…+6 °C). Термометр или другое место, где вы смотрите температуру в игре, может учитывать другую зону или другую точку. На границах зон разница видна сильнее всего.
- **Во время сна, парома и перемотки времени** игра эту цифру не даёт. Плагин считает температуру по своей модели климата (страна или штат, месяц, час) и после этого снова подтягивается к цифре игры. Пока подтягивается, разница бывает в несколько градусов.
- **Месяц для своей модели** берётся из календаря DriverDesk (если он установлен) или по часам компьютера. Если игровое время года отличается, своя модель тоже даёт небольшую разницу, пока цифры игры нет.
- На пульте температура **округлена до целых градусов.**

Если игра обновится и плагин не найдёт температуру в её памяти, он перейдёт на свою модель климата. Об этом будет строка в `game.log.txt`.

### Заправка агрегата

- Агрегат заправляется **только на АЗС**: встаньте у колонки (не дальше ~15 м от точки заправки) или заправьте тягач — пока тягач заправляется, можно заправить и агрегат. Затем F5 → «Заправка» → `Num +`. Заправить где угодно на стоянке можно, если поставить `refuel_anywhere = on`.
- Бак заполняется до 240 л. **Деньги списываются с банковского счёта в игре** по цене топлива на этой заправке. Сколько заправлено в этом месяце (литры и деньги), видно на пульте.
- Счёт плагин находит в памяти игры примерно через 20 секунд после загрузки профиля. Если сразу не нашёл, сумма копится и списывается, как только счёт найдётся.
- В TruckersMP деньги не списываются.

### Оценка рейса

- Допуск датчика — **0,5 °C**: при границе груза +8 °C значение +8,5 °C — ещё норма.
- **Первые 30 игровых минут** вне диапазона за рейс прощаются (погрузка, пуск агрегата).
- Дальше каждый градус за границей каждую минуту добавляет 1 °C·мин: до 60 — «небольшое отклонение», до 300 — «груз повреждён», больше — «груз испорчен».
- Оценка — только на пульте и в журнале плагина. **Деньги за рейс в игре она не меняет.**
- Прицеп, который плагин впервые видит уже с грузом, считается подготовленным: агрегат включён, кузов на рекомендуемой температуре.
- После загрузки сохранения плагин берёт состояние рефа из своей записи, если она сделана не раньше чем за 30 игровых минут до сохранения. Иначе реф считается исправно работавшим, без штрафа.

### Звуковой мод рефрижератора

Плагин рассчитан на работу вместе с модом звука рефрижератора:

- ETS2: [IberFrío — звук рефрижератора](https://steamcommunity.com/sharedfiles/filedetails/?id=3824488692)
- ATS: [Midwest Reefer — звук рефрижератора](https://steamcommunity.com/sharedfiles/filedetails/?id=3826434216)

Мод сам по себе включает и выключает звук рефа **действием игры «мигнуть дальним светом»**. Плагин управляет модом через это же действие:

1. В настройках управления игры поставьте «мигнуть дальним светом» на **«-» (минус основной клавиатуры)**. Плагин сам читает эту клавишу из настроек управления игры (профиля), поэтому если вы поставили «мигнуть дальним» на другую свободную клавишу, он её узнает. Если «мигнуть дальним» стоит на J, плагин выведет жёлтое предупреждение. `sound_key` в `ReeferDesk.ini` — запасной вариант, если настройки игры прочитать не удалось.
2. Клавиша **J** становится кнопкой агрегата (`reefer_key = J`). Нажали J на стоянке — агрегат на пульте включился или выключился, и плагин сам «мигает дальним» (держит минус 0,3 с) — мод играет пуск или остановку.
3. Дальше **звук всегда следует за агрегатом:**
   - включили или выключили агрегат на пульте — звук пуска или остановки;
   - СТАРТ-СТОП заглушил двигатель — гул стихает; запустил снова — снова пуск и гул;
   - кончилось топливо — агрегат глохнет вместе со звуком.
4. **Сцепка:** мод при сцепке сам запускает звук рефа, плагин при этом включает агрегат.
5. **Расцепка:** через 5 секунд после настоящей расцепки звук считается выключенным. Без прицепа J ничего не включает.
6. После **загрузки сохранения** мод молчит. Плагин подождёт около 8 секунд и, если агрегат включён, сам запустит звук.

**Важно:**

- Если «мигнуть дальним» оставить на J, плагин будет жать минус, а игра его не услышит: звук и пульт разойдутся.
- Сам свет при этом мигает, как обычно (это действие игры). Если вам нужно мигнуть дальним в дороге, нажмите минус — плагин заметит это нажатие и тоже переключит агрегат (как будто вы нажали кнопку рефа).
- У мода есть защита от двойного нажатия 1,5 с. Плагин её учитывает, поэтому звук иногда переключается не мгновенно, а через секунду-две.
- **Иногда плагин путает, включён реф или выключен.** Чаще всего — после погрузки или выгрузки груза и после загрузки сохранения: пульт показывает, что агрегат выключен, а звук рефа играет (или наоборот). Чтобы выровнять, **включите и выключите реф несколько раз** (кнопкой J или на пульте), пока пульт и звук не совпадут. Если не помогло — отцепите прицеп, подождите 5 секунд и прицепите снова: при сцепке звук и агрегат включаются вместе.
- **J на ходу агрегат не переключает** — только на стоянке. А «мигнуть дальним» (минус) мод слушает всегда, поэтому если мигнуть дальним в дороге, агрегат и звук переключатся и на ходу. Хотите просто мигнуть фарами — помните об этом.

### Без звукового мода

Если звукового мода у вас нет, в `ReeferDesk.ini` поставьте:

```
sound_mod = off
```

Иначе плагин будет «мигать дальним» при каждом пуске и остановке агрегата — фары будут моргать сами.

С `sound_mod = off`:

- агрегат включается и выключается **только на пульте** (F5 → «Агрегат»); клавиша J плагином не используется;
- клавишу «мигнуть дальним» менять не нужно;
- всё остальное (температура, режимы, топливо, оценка рейса) работает так же.

### Файлы плагина

Плагин сам создаёт рядом с собой:

- `ReeferDesk.ini` — настройки (клавиши, время, размер окон, язык, звук);
- `ReeferDesk_data.ini` — прицепы (по номеру), текущий рейс, журнал 30 последних рейсов, заправки по месяцам;
- `ReeferDesk_thermo.csv` — запись температуры рейса каждые 10 минут (можно построить график в Excel).

Чтобы начать всё заново, закройте игру и удалите `ReeferDesk_data.ini` и `ReeferDesk_thermo.csv`. После правки `ReeferDesk.ini` перезапустите игру.

### Настройки `ReeferDesk.ini`

| Строка | По умолчанию | Что значит |
|---|---|---|
| `panel` | `F5` | открыть пульт / следующая кнопка |
| `mini` | `F9` | мини-окно |
| `next` | `Ctrl+F5` | закрыть пульт |
| `plus` / `minus` | `NumPlus` / `NumMinus` | изменить выбранное |
| `month` | `auto` | месяц для своей модели климата: `auto` (календарь DriverDesk или часы ПК) или 1…12 |
| `clock` | `real` | `real` — реальное время ×`speed`, `game` — игровое |
| `speed` | `8` | ускорение агрегата при `clock = real` |
| `refuel_anywhere` | `off` | `on` — заправка агрегата на любой стоянке |
| `scale` | `1.0` | размер окон, 0.6 … 2 |
| `mini_position` | `right` | мини-окно справа вверху или `left` (слева, под мини-окном DriverDesk) |
| `mini_look` | (прибор) | `classic` — прежний простой вид мини-окна |
| `language` | `auto` | `auto` — язык системы; или свой: `en`, `ru`, `de`, `fr`, `es`, `it`, `pl`, `pt`, `tr`, `cs`, `nl`, `ro`, `hu` |
| `units` | `auto` | градусы: `auto` — как в настройках игры (Цельсий / Фаренгейт), `C` или `F` |
| `sound_mod` | `on` | связь со звуковым модом рефа |
| `sound_key` | `Minus` | клавиша «мигнуть дальним», если её не удалось прочитать из настроек игры (обычно плагин находит её сам) |
| `reefer_key` | `J` | кнопка агрегата |

### Если что-то не так

- **Пульт не открывается:** проверьте, что плагин в папке `bin\win_x64\plugins`, что при запуске вы нажали OK на вопросе о плагинах, а на Steam Deck игра запущена через Proton.
- **Вместе с пультом отдаляется карта навигатора:** снимите F5 с «Навигация: отдалить».
- **Звук рефа и пульт не совпадают:** «мигнуть дальним» должно стоять на минусе основной клавиатуры (в ETS2 и в ATS — отдельно; на Steam Deck — свои настройки). Если клавиша стоит правильно, а расхождение появилось после погрузки, выгрузки или загрузки сохранения — включите и выключите реф несколько раз, пока пульт и звук не совпадут (или перецепите прицеп).
- **Окна ReeferDesk и DriverDesk мешают друг другу, мини-окна не открываются вместе:** проверьте, что версии обоих плагинов одинаковые, и поставьте обе одной версии.
- **Фары моргают сами:** у вас нет звукового мода — поставьте `sound_mod = off`.
- **Деньги за топливо агрегата не списались:** подождите — счёт находится в памяти через ~20 с после загрузки, сумма спишется позже.
- Плагин пишет о себе в `game.log.txt` (папка игры в «Документах») строками, начинающимися с `[ReeferDesk]` (или `ambient:`, `bank:`).

---

## English

**Feel like a reefer driver.** ReeferDesk turns a refrigerated trailer into a living refrigeration unit. You switch the unit on yourself, set the temperature for the cargo, choose the operating mode and refuel the unit's own tank. The plugin checks that the load arrives unspoiled. Forget to start the unit and you deliver damaged goods.

A plugin for **single-player** **Euro Truck Simulator 2** and **American Truck Simulator**. Windows (64-bit), Steam Deck through Proton. Version **1.4.4** — the same number as the [DriverDesk](https://github.com/aleksandrstaryi/driverdesk) plugin.

> This is a `.dll` plugin, not an `.scs` mod, so it cannot be on the Steam Workshop — download it here.

**New in 1.4.4:** the panel works with the Snowy Moon lighting mod (and other mods that put their own `dxgi.dll` in the game folder: ReShade, OptiScaler) — before, the plugin windows did not show with them.

### Features

- **Unit:** on/off, setpoint from −30 to +30 °C, two modes — **CONTINUOUS** and **CYCLE-SENTRY** (details below).
- **Box temperature is really simulated:** heat exchange with the outside, cargo slows warming and cooling, the unit cools or heats with real power; the colder the box, the slower further cooling.
- **Outside temperature comes from the game itself** (seasonal weather mods affect it too) — see "Outside temperature".
- **Cargo profiles:** allowed range and suggested setpoint for ETS2 and ATS reefer cargo. Frozen cargo is exactly −25 °C. For "strict" cargo (frozen, range ≤ 2 °C, vaccines) the panel advises CONTINUOUS mode — advice, not a lock.
- **Trip grading** in °C·minutes: compliant, minor excursion, damaged, spoiled.
- **Own 240 l unit tank.** Refuel at a fuel station; **money is taken from your in-game bank account** at the local fuel price.
- **Scale on the display:** green zone — cargo range, white tick — setpoint, dot — current box temperature.
- **Mini window** with the box temperature, styled as an instrument.
- **On-screen notices:** out of range / back in range, 20 l left, out of fuel, unit off with cargo loaded, "truck is refuelling — you can refuel the reefer".
- **Same units as the game:** if Fahrenheit is selected in the game settings, the panel, the mini window and the cargo temperature are shown in °F, otherwise in °C.
- **Touch screen** on Steam Deck.
- **Works with the reefer sound mod:** start, running and stop sounds match the panel (details below).
- **Works alongside DriverDesk:** windows do not clash, mini windows open together, the date for the weather comes from the DriverDesk calendar. **They work together only if ReeferDesk and DriverDesk have the same version** (e.g. both 1.4.3). Update both plugins at the same time.
- **13 languages:** English, Russian, German, French, Spanish, Italian, Polish, Portuguese, Turkish, Czech, Dutch, Romanian, Hungarian. The language follows your system language (on Steam Deck — the SteamOS language); you can set another one in `ReeferDesk.ini`. If your system language is not in the list, English is used.

### Installation

1. Close the game.
2. Put `ReeferDesk.dll` into the game's plugins folder (create `plugins` if it is missing):
   - ETS2: `...\steamapps\common\Euro Truck Simulator 2\bin\win_x64\plugins\`
   - ATS: `...\steamapps\common\American Truck Simulator\bin\win_x64\plugins\`
   - Steam Deck: `/home/deck/.local/share/Steam/steamapps/common/<game>/bin/win_x64/plugins/`
3. **Steam Deck / Linux:** the plugin is a Windows file, so run the game through Proton: Steam → game → Properties → Compatibility → "Force the use of a specific Steam Play compatibility tool". The native Linux build will not load it.
4. On start the game asks about "advanced SDK features" (plugins) — press **OK**.
5. **Set the game keys** (Options → Controls):
   - **F5:** unbind it from "Navigation: zoom out", or the navigation map will zoom together with the panel.
   - **"Flash high beam":** put it on **"-" (main keyboard minus, not the numpad one)**; it is usually on J. This is needed for the sound mod and frees J for the unit (see "Reefer sound mod").
6. Start the game, couple a refrigerated trailer and press **F5**.

### Keys

| Key | What it does |
|---|---|
| `F5` | open the panel; when open — next panel button |
| `Num +` / `Num −` or arrows `→` / `←` | change the selected button: on/off, setpoint up/down, mode, refuel. Hold on the setpoint to change faster |
| `Ctrl+F5` | close the panel |
| `F9` | mini window with the box temperature (with DriverDesk — together with its tachograph mini window) |
| `J` | unit on / off without the panel (with the sound mod, see below); the screen shows "Reefer: ON" or "Reefer: OFF" |

**Controls work only when parked.** While driving the panel opens but nothing can be changed.

**Steam Deck touch:** tap a panel button to select it; tap the selected button again — left half is "−", right half is "+" (they are drawn on it). Hold on the setpoint to change faster. The cross at the top right closes the panel. Map F5 (and optionally F9 and J) to free buttons in your Steam Input layout to open the panel.

### The panel

- **The panel works only with a refrigerated trailer** (with a refrigeration unit). Without a trailer it says "No trailer attached"; with any other trailer — curtain, tanker, **insulated** (an insulated box without a unit) — "This trailer has no refrigeration unit".
- **Uncoupled the reefer** — 5 seconds later the panel says "No trailer attached". An uncoupled trailer stays as it was: the unit does not run, no fuel is used, the box temperature does not change. Couple it again and everything continues from the same point.
- **Display** (left): box temperature, setpoint, mode, what the unit is doing (ENGINE STARTING, COOLING, HEATING, HOLDING SETPOINT, CYCLE-SENTRY: STANDBY, OUT OF FUEL, UNIT OFF), engine lamp and the cargo range scale.
- **Box temperature colour:** green — fine; yellow — more than 2 °C away from the setpoint; red — out of the cargo range or out of fuel.
- **Right side:** unit fuel (litres and hours left), refuelled this month (litres and money), cargo and its allowed range.
- **Buttons:** Reefer, Setpoint, Mode, Refuel.
- **Bottom line:** during a trip — within range / out of range by … °C and the trip grade; without a trip — the result of the last trip.

### Operating modes

**CONTINUOUS.** The engine runs all the time and holds the setpoint steadily. Higher fuel use: a full tank lasts about **84 in-game hours**.

**CYCLE-SENTRY** (start-stop, like Thermo King Cycle-Sentry). Economy mode: a full tank lasts about **132 in-game hours**.

1. The unit brings the box to the setpoint.
2. Once the temperature is exactly on the setpoint and the engine has run for at least a few minutes, the unit **shuts down** — "CYCLE-SENTRY: STANDBY".
3. While stopped, the box **drifts towards the outside temperature** — warms in summer, cools in winter. The bigger the difference between setpoint and outside, the faster it drifts.
4. When the box is about **1.5 °C** away from the setpoint, the unit starts again and quickly brings it back. The restart is timed so that the box does not drift further than 1.5 °C while the engine starts.
5. The cycle repeats.

How fast (default settings, real time):

- **Standby between starts** usually lasts a few minutes. With a big difference to the outside (e.g. +2 °C in the box, +30 °C outside) the box drifts fast and the unit starts more often. If the outside is close to the setpoint, the unit can stay off for a long time — there is nothing to catch up.
- An **empty box** drifts faster; a **loaded box** about one and a half times slower — the cargo holds the cold.
- **Running after a start:** about a minute — 1.5 °C is recovered quickly (not slower than 0.5 °C per unit minute).
- **With the unit fully off,** the box slowly reaches the outside temperature.

For strict cargo (frozen −25 °C, narrow range, vaccines) the ±1.5 °C swing can take the box out of range, so the panel advises CONTINUOUS mode. You can still switch.

### How time runs

- By default the unit runs on **real minutes sped up 8 times** (`clock = real`, `speed = 8`), so you see cooling and start-stop cycles while driving: an empty box cools from 0 to −30 °C in about 5 real minutes.
- **Game paused** — the unit is paused too.
- **Sleep and ferry** — the plugin catches up for the skipped game time: the box warms or cools, fuel is used.
- **Fuel** is used by **in-game time** — while driving, sleeping and on ferries: 240 l ≈ 84 in-game hours CONTINUOUS, ≈ 132 in-game hours CYCLE-SENTRY (about 3.5 and 5.5 in-game days). While the unit is on, fuel is used during CYCLE-SENTRY standby too; a switched-off unit uses no fuel.
- `clock = game` switches the unit to game time.

### Outside temperature

The outside temperature is in the panel header. The plugin **reads it from the game's memory once a second** — the temperature the game itself calculates from the local climate, time of day and weather (clear or bad). Seasonal weather mods change exactly this value, so in winter with such mods the panel shows real sub-zero numbers.

**The panel value can differ from what you see in the game by up to 5 °C.** This is normal and barely affects the unit. Why:

- The plugin takes the value the game calculates for **roadside weather boards**. The game computes it for the climate zone of the area, and zones have their own corrections: colder in mountains and the north (down to −5…−10 °C), warmer in deserts (+2…+6 °C). The thermometer or other place where you look at the temperature in the game may use a different zone or point; the difference is largest near zone borders.
- **During sleep, ferries and time skips** the game does not provide this value. The plugin uses its own climate model (country or state, month, hour) and then pulls back to the game's number; while it does, the difference can be a few degrees.
- **The month for the own model** comes from the DriverDesk calendar (if installed) or the PC clock; if the in-game season differs, the model differs a little until the game's value is back.
- The panel shows **whole degrees.**

If a game update moves the value and the plugin cannot find it, the plugin falls back to its own climate model (logged in `game.log.txt`).

### Refuelling the unit

- **Only at a fuel station:** stop at a pump (within ~15 m of the refuel point) or refuel the truck — while the truck is refuelling you can refuel the unit too. Then F5 → "Refuel" → `Num +`. `refuel_anywhere = on` allows refuelling at any stop.
- The tank is filled to 240 l. **Money is taken from your in-game bank account** at the local fuel price. Litres and money refuelled this month are shown on the panel.
- The plugin finds the bank account in memory about 20 seconds after the profile loads; if not found right away, the amount is kept and charged once the account is found.
- Nothing is charged in TruckersMP.

### Trip grading

- Sensor tolerance **0.5 °C**: with a +8 °C limit, +8.5 °C is still fine.
- **The first 30 game minutes** out of range per trip are forgiven (loading, unit start-up).
- After that every degree beyond the limit adds 1 °C·min each minute: up to 60 — minor excursion, up to 300 — damaged, above — spoiled.
- The grade is shown only on the panel and in the plugin's log; **it does not change the game's job payment.**
- A trailer first seen with cargo already loaded counts as prepared (unit on, box at the recommended temperature).
- After loading a save, the plugin restores the reefer state from its own record if it is no older than 30 game minutes before the save; otherwise the reefer is treated as having worked properly, without penalty.

### Reefer sound mod

The plugin is designed to work with the reefer sound mod:

- ETS2: [IberFrío — reefer sound](https://steamcommunity.com/sharedfiles/filedetails/?id=3824488692)
- ATS: [Midwest Reefer — reefer sound](https://steamcommunity.com/sharedfiles/filedetails/?id=3826434216)

The mod switches the reefer sound on and off with the game action **"Flash high beam"**. The plugin controls the mod through the same action:

1. In the game's controls, put "Flash high beam" on **"-" (main keyboard minus)**. The plugin reads this key from the game's control settings (the profile) itself, so if you put "Flash high beam" on another free key, it finds it. If "Flash high beam" is on J, the plugin shows a yellow warning. `sound_key` in `ReeferDesk.ini` is only a fallback when the game settings cannot be read.
2. **J** becomes the unit button (`reefer_key = J`). Press J while parked — the unit on the panel turns on or off, and the plugin "flashes the high beam" itself (holds minus for 0.3 s) — the mod plays the start or stop sound.
3. From then on **the sound always follows the unit:**
   - unit switched on/off on the panel — start/stop sound;
   - CYCLE-SENTRY stops the engine — the hum stops; restarts — start sound and hum again;
   - out of fuel — the unit and its sound stop.
4. **Coupling:** the mod starts the reefer sound when you couple; the plugin switches the unit on.
5. **Uncoupling:** 5 seconds after a real uncoupling the sound counts as off; without a trailer J does nothing.
6. After **loading a save** the mod is silent; about 8 seconds later the plugin starts the sound itself if the unit is on.

**Important:**

- If "Flash high beam" stays on J, the plugin presses minus but the game does not react, and the sound and the panel get out of sync.
- The lights still flash as usual (it is the game's action). If you flash the high beam yourself with minus, the plugin notices it and switches the unit too (as if you pressed the reefer button).
- The mod has a 1.5 s double-press guard; the plugin respects it, so the sound sometimes switches a second or two later.
- **Sometimes the plugin mixes up whether the reefer is on or off** — most often after loading or unloading cargo and after loading a save: the panel shows the unit off while the reefer sound is playing (or the other way round). To realign, **switch the reefer on and off a few times** (with J or on the panel) until the panel and the sound match. If that does not help, uncouple the trailer, wait 5 seconds and couple it again: on coupling the sound and the unit start together.
- **J does not switch the unit while driving** — only when parked. But the mod always listens to "Flash high beam" (minus), so flashing the high beam on the road switches the unit and the sound even while driving. Keep that in mind if you just want to flash your lights.

### Without the sound mod

If you do not use the sound mod, set in `ReeferDesk.ini`:

```
sound_mod = off
```

Otherwise the plugin will "flash the high beam" at every unit start and stop — your headlights will blink by themselves.

With `sound_mod = off`:

- the unit is switched **only on the panel** (F5 → "Reefer"); the J key is not used by the plugin;
- you do not need to move "Flash high beam";
- everything else (temperature, modes, fuel, trip grading) works the same.

### Plugin files

Created next to the plugin:

- `ReeferDesk.ini` — settings (keys, time, window size, language, sound);
- `ReeferDesk_data.ini` — trailers (by plate), current trip, last 30 trips, refuels per month;
- `ReeferDesk_thermo.csv` — trip temperature every 10 minutes (you can chart it in Excel).

To start over, close the game and delete `ReeferDesk_data.ini` and `ReeferDesk_thermo.csv`. Restart the game after editing `ReeferDesk.ini`.

### `ReeferDesk.ini` settings

| Line | Default | Meaning |
|---|---|---|
| `panel` | `F5` | open panel / next button |
| `mini` | `F9` | mini window |
| `next` | `Ctrl+F5` | close panel |
| `plus` / `minus` | `NumPlus` / `NumMinus` | change the selected button |
| `month` | `auto` | month for the own climate model: `auto` (DriverDesk calendar or PC clock) or 1…12 |
| `clock` | `real` | `real` — real time × `speed`, `game` — game time |
| `speed` | `8` | unit speed-up with `clock = real` |
| `refuel_anywhere` | `off` | `on` — refuel the unit at any stop |
| `scale` | `1.0` | window size, 0.6 … 2 |
| `mini_position` | `right` | mini window top right, or `left` (under the DriverDesk mini window) |
| `mini_look` | (instrument) | `classic` — the old simple mini window |
| `language` | `auto` | `auto` — system language; or one of `en`, `ru`, `de`, `fr`, `es`, `it`, `pl`, `pt`, `tr`, `cs`, `nl`, `ro`, `hu` |
| `units` | `auto` | degrees: `auto` — as in the game settings (Celsius / Fahrenheit), `C` or `F` |
| `sound_mod` | `on` | link with the reefer sound mod |
| `sound_key` | `Minus` | "Flash high beam" key, used only if it cannot be read from the game settings (normally found automatically) |
| `reefer_key` | `J` | unit button |

### Troubleshooting

- **Panel does not open:** check the plugin is in `bin\win_x64\plugins`, that you pressed OK on the plugin question at start, and on Steam Deck that the game runs through Proton.
- **The navigation map zooms with the panel:** unbind F5 from "Navigation: zoom out".
- **Reefer sound and panel out of sync:** "Flash high beam" must be on the main keyboard minus (set separately in ETS2 and ATS; Steam Deck has its own settings). If the key is right and the mismatch appeared after loading, unloading or loading a save, switch the reefer on and off a few times until the panel and the sound match (or recouple the trailer).
- **ReeferDesk and DriverDesk windows clash, mini windows do not open together:** check that both plugins have the same version and install matching versions.
- **Headlights blink by themselves:** you do not have the sound mod — set `sound_mod = off`.
- **Unit fuel was not charged:** wait — the account is found about 20 s after loading, the amount is charged later.
- The plugin logs into `game.log.txt` (game folder in Documents), lines starting with `[ReeferDesk]` (or `ambient:`, `bank:`).

---

Все права защищены, исходный код закрыт. / All rights reserved, the source code is closed.
