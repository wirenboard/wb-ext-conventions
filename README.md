# Нейтральное описание устройств Wiren Board

Конвенция описывает устройство Wiren Board **один раз** в нейтральных терминах — и оно попадает
в разные умные дома (Home Assistant, Apple Home, Matter-экосистемы, облачные ассистенты) через
адаптеры, без ручной привязки к каждой цели отдельно.

Вход — обычный WB MQTT (`/devices/<id>/controls/<control>` + `/meta`). Ядро **не заменяет**
WB-конвенцию, а надстраивает над ней смысловой слой.

> Не заменяет существующие мосты (WB→HA discovery, SprutHub→HomeKit) там, где они уже
> работают; ядро окупается ради облаков РФ и единого описания на все цели сразу.

## Идея

- **Нейтральное ядро** (модель + словарь ролей) + **адаптеры** к целям.
- Значения в ядре нейтральны (не под конкретную цель): кодировку под цель делает адаптер.
- Ядро — тонкий переводчик и зеркало, **не владелец логики**: поведение приборов оно отражает,
  а не создаёт.

## Модель: устройство → сервис → свойство

Три уровня, как у Apple (Accessory → Service → Characteristic) и Matter (Node → Endpoint → Cluster).

```
device                # контейнер/модуль
  uid                 # стабильный ключ (не имя) — по нему цепляются адаптеры
  name                # { ru, en }
  description         # свободная заметка оператора (опц.)
  aliases             # синонимы для голоса { ru: […], en: […] } (опц.)
  area                # uid комнаты (опц.)
  model_info          # manufacturer/model/serial/firmware (опц.)
  services[]          # одна или несколько типизированных единиц
service               # типизированная единица (лампа, датчик, реле)
  sid                 # стабильный ключ
  name                # { ru, en }
  description         # заметка (опц.)
  aliases             # синонимы для голоса (опц.)
  type                # из каталога — тип живёт здесь
  properties[]
property
  pid                 # стабильный ключ
  role                # смысл (on_off, temperature, brightness…) — из словаря
  kind                # вид роли (см. ниже)
  value_type          # bool / number / string / color
  access              # read | readwrite
  unit                # единица (опц.)
  range               # { min, max, step } (опц.)
  name                # человекочитаемый ярлык (опц., без алиасов)
  binding             # привязка к WB-топику (см. ниже)
```

Один модуль держит несколько сервисов: MSW = `temperature_sensor` + `humidity_sensor` + `co2_sensor`;
6-канальное реле = 6 × `switch`, у каждого своё имя и алиасы («Свет на кухне», «Вытяжка»…).
Ключи `uid`/`sid`/`pid` **стабильны** — переименование не ломает привязку.

## Роли и нейтральные значения

**Роль** — смысл свойства: `on_off`, `brightness`, `color`, `color_temperature`, `temperature`,
`target_temperature`, `mode`, `position`, `contact`, `motion`, `illuminance`, `power`, `energy`,
`press`, … Плюс универсальные (escape): `value` (число + единица), `text`.

Значения нейтральны: яркость `0–100 %`, цвет — оттенок+насыщенность, режим — словом (`heat`/`off`).

**Вид роли** (задаёт тип значения, доступ и как поступить с незнакомой ролью):
`measurement` · `accumulation` · `binary_state` · `level` · `enumeration` · `color` · `event` ·
`command` · `text`.

## Каталог типов

Базовый набор для жилого умного дома (промышленную автоматику, медиа, сложную энергетику не берём).
Тип = набор обязательных и опциональных ролей. Обязательные зеркалят mandatory-кластеры цели
(прежде всего Matter). К каждому типу прилагается машиночитаемый шаблон (один файл на тип).

| Тип | Обязательно | Опционально |
|---|---|---|
| `switch`, `outlet` | `on_off` | — |
| `light` | `on_off` | `brightness`, `color_temperature`, `color` (цвет/CT ⇒ `brightness`) |
| `temperature_sensor` | `temperature` | — |
| `humidity_sensor` | `humidity` | — |
| `illuminance_sensor` | `illuminance` | — |
| `co2_sensor` | `co2` | — |
| `contact_sensor` | `contact` | — |
| `motion_sensor` / `occupancy_sensor` | `motion` / `occupancy` | — |
| `leak_sensor` / `smoke_sensor` | `leak` / `smoke` | — |
| `power_sensor` / `energy_meter` | `power` / `energy` | — |
| `button` | `press` | — |
| `cover` | `position` | `on_off` |

**Свет — один тип `light`** (не четыре): возможности определяются тем, **что реально привязано**.
Конкретный Matter device type (On/Off · Dimmable · CT · Extended) адаптер выводит сам.

Приборы с саморегуляцией (`thermostat`, `air_conditioner`, `lock`) — только как **профиль реального
устройства** (или готового контура на wb-rules), без синтеза логики. `generic_sensor` / `custom` —
для того, что не лезет в стандартные типы.

## Привязка к WB (`binding`)

Свойство связывается с WB-топиком; при необходимости значение конвертируется через `transform`.

```yaml
binding:
  state: /devices/wb-led_42/controls/RGB Brightness        # чтение
  command: /devices/wb-led_42/controls/RGB Brightness/on   # запись (для readwrite)
  transform:
    type: scale            # boolean | scale | enum | rgb_hs | convert
    from:
      min: 0
      max: 255             # сырой WB-диапазон
    to:
      min: 0
      max: 100             # нейтральная шкала
```

`transform` почти всегда выводится автоматически по `type`/`units`/`enum`.

## Обмен: ядро ↔ адаптер

Две карты значений, не путать:

- **WB ↔ ядро** — в конфиге, через `binding`/`transform`: сырое WB-значение конвертируется в
  нейтральное (`"1"` ↔ `true`, `0–255` ↔ `0–100`). Конвертация — **один раз, при привязке**.
- **ядро ↔ цель** — в адаптере: нейтральное значение кодируется под конкретную цель
  (`true` → Matter bool; `heat` → код режима цели). У каждой цели своя карта.

Запись идёт тем же путём наоборот: цель → ядро → WB (`/on`), факт возвращается из `/state`.

## Автообнаружение из `/meta`

Роль и параметры определяются по `/meta` контрола, а не угадываются:

| поле `/meta` | что даёт |
|---|---|
| `type` | вид / кандидат роли |
| `units` | единица + уточнение роли |
| `readonly` | доступ (датчик или управление) |
| `min`/`max`/`step` | диапазон / пересчёт шкалы |
| `enum` | варианты для `enumeration` |
| `error` | доступность устройства |

Многозначное (`range`, `alarm`) уточняет оператор.

### Диапазоны

`min`/`max`/`step` живут на свойстве в `range`. Для фиксированных шкал (`brightness`, `position`)
в `range` — нейтраль `0–100`, а сырые WB-границы уходят в `transform.scale.from`. Для
девайс-зависимых (`color_temperature`, `target_temperature`) `range` берётся из `/meta`.
Приоритет: правка оператора → `/meta` → дефолт роли.

## Конфиг

Один файл: комнаты + устройства.

```yaml
rooms:
  - uid: room_kitchen
    name:
      ru: Кухня
  - uid: room_living
    name:
      ru: Гостиная

devices:
  # многоканальный модуль: одинаковые сервисы, у каждого своё имя и алиасы
  - uid: dev_kitchen_relay
    name:
      ru: Реле в щитке
    area: room_kitchen
    services:
      - sid: svc_k1
        type: switch
        name:
          ru: Свет на кухне
        aliases:
          ru:
            - кухонный свет
        properties:
          - pid: p_k1
            role: on_off
            binding:
              state: /devices/wb-mr6cu_50/controls/K1
              command: /devices/wb-mr6cu_50/controls/K1/on
              transform:
                type: boolean

  # один модуль MSW: разнотипные сервисы, все датчики — только на чтение
  - uid: dev_msw_living
    name:
      ru: Датчик в гостиной
    area: room_living
    services:
      - sid: svc_temp
        type: temperature_sensor
        name:
          ru: Температура
        properties:
          - pid: p_temp
            role: temperature
            unit: deg C
            access: read
            binding:
              state: /devices/wb-msw-v3_42/controls/Temperature
      - sid: svc_hum
        type: humidity_sensor
        name:
          ru: Влажность
        properties:
          - pid: p_hum
            role: humidity
            unit: "%"
            access: read
            binding:
              state: /devices/wb-msw-v3_42/controls/Humidity
      - sid: svc_co2
        type: co2_sensor
        name:
          ru: CO2
        properties:
          - pid: p_co2
            role: co2
            unit: ppm
            access: read
            binding:
              state: /devices/wb-msw-v3_42/controls/CO2
```

## Границы

- **Поведение не синтезируем.** Контур регулирования живёт в приборе или в готовом wb-rules;
  ядро его **оборачивает** профилем, но не создаёт.
- **Запись** наследует WB (`/on` → команда, `/state` → факт), несколько писателей — «последний
  победил», без арбитража в ядре.

## Адаптеры

Собранное описание публикуется обратно как **виртуальное WB-устройство** (vdev) в MQTT, откуда его
берут адаптеры:

- **Home Assistant** — через MQTT discovery (формат, дёшево).
- **Matter-мост** — Apple/Google/Alexa/SmartThings одним мостом; нужен хаб экосистемы в сети,
  набор типов ограничен поддержкой цели.
- **Облачные ассистенты** (Яндекс/Сбер) — через их API, без хаба.


