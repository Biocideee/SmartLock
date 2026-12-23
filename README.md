# SmartLock

Навчальний командний проєкт: прототип розумного замка на STM32 (КПІ ім. Ігоря Сікорського, ФІОТ, осінь 2026). Пристрій керує засувкою, перевіряє код доступу, виявляє рух, удари та відкриття дверей, робить знімок і зберігає журнал подій.

Одну й ту саму систему реалізовано трьома способами: super loop, FreeRTOS та активні об'єкти QP/C. Результати порівняно на реальному стенді.

Це мій форк [командного репозиторію](https://github.com/maxim23417366/SP_Labs).

<img src="docs/lab_4/img/stand5.jpg" alt="Дверцята стенда: камера та датчик руху" width="420"> <img src="docs/lab_4/img/stand_overview.jpg" alt="Стенд у зборі: плата, макетка, датчики" width="340">

**Технології:** C, STM32F411 (NUCLEO-F411RE), STM32 HAL, FreeRTOS, QP/C, Unity, Docker, GitHub Actions, Python

## Можливості

- блокування кнопкою із затримкою 15 секунд, лише за зачинених дверей
- розблокування кодом із чотирьох кнопок
- виявлення руху (PIR), ударів (MPU-6050) і відкриття дверей (геркон)
- знімок камерою OV7670 у разі руху або удару
- журнал подій і кадри в зовнішній пам'яті W25Q64, які зберігаються після вимкнення живлення
- контроль температури, вологості й тиску (DHT11, BMP180)
- команди та діагностика через UART

Повний опис вимог: [PRD.md](docs/PRD.md).

## За що я відповідав

Код моєї частини написано за допомогою ШІ. Мої pull request у командному репозиторії: [повний список](https://github.com/maxim23417366/SP_Labs/pulls?q=is%3Apr+author%3ABiocideee).

| Частина | Код | Pull request |
|---|---|---|
| Активні об'єкти I2cBus, Flash, Storage, Console, Env (5 з 9) | [firmware/App/ao](firmware/App/ao) | [#109](https://github.com/maxim23417366/SP_Labs/pull/109), [#110](https://github.com/maxim23417366/SP_Labs/pull/110), [#122](https://github.com/maxim23417366/SP_Labs/pull/122) |
| Журнал подій у Flash із CRC і відновленням після перезапуску | [flash_log.c](firmware/Devices/flash_log.c) | [#32](https://github.com/maxim23417366/SP_Labs/pull/32) |
| Збереження кадрів камери у Flash | [frame_store.c](firmware/Devices/frame_store.c) | [#33](https://github.com/maxim23417366/SP_Labs/pull/33) |
| Відновлення шини I²C після збою без перезапуску плати | [platform_bus.c](firmware/Platform/platform_bus.c) | [#30](https://github.com/maxim23417366/SP_Labs/pull/30) |
| Драйвери та UART під FreeRTOS | [platform_os.c](firmware/Platform/platform_os.c), [uart_os.c](firmware/Platform/uart_os.c) | [#80](https://github.com/maxim23417366/SP_Labs/pull/80), [#81](https://github.com/maxim23417366/SP_Labs/pull/81) |
| Втрата кадрів і записів журналу під потоком UART | [uart_tx.c](firmware/Platform/uart_tx.c) | [#99](https://github.com/maxim23417366/SP_Labs/pull/99) |
| Збірки для тестових сценаріїв FreeRTOS і QP/C | [os_scenario.c](firmware/Core/Src/os_scenario.c), [qp_scenario.c](firmware/Core/Src/qp_scenario.c) | [#88](https://github.com/maxim23417366/SP_Labs/pull/88), [#127](https://github.com/maxim23417366/SP_Labs/pull/127) |

## Порівняння трьох підходів

Результати команди з [підсумкового звіту](docs/lab5-report.md):

| Метрика | Super loop | FreeRTOS | QP/C |
|---|---|---|---|
| Виконані вимоги | 8 із 15 | 15 із 15 | 15 із 15 |
| Найдовша реакція на рух під навантаженням | 47,8 мс | 1,12 мс | 3,12 мс |
| Втрачені рядки діагностики під навантаженням | 1445 | 20 | 0 |
| Flash | 68,7 КБ | 92,3 КБ | 108,4 КБ |
| RAM | 53,8 КБ | 76,3 КБ | 87,5 КБ |

Висновок команди: для цього пристрою найкраще підходить FreeRTOS. Він виконує ті самі вимоги, що й QP/C, але потребує менше пам'яті. Умови вимірювань і застереження описано в [comparison.md](docs/comparison.md).

## Архітектура

Фінальна версія складається з дев'яти активних об'єктів, які обмінюються подіями. Кожен спільний ресурс (I²C, Flash, UART) має одного власника.

- [Схема активних об'єктів](docs/qp-design.md)
- [Діаграми станів](docs/statecharts/README.md)

Попередні версії збережено в тегах `lab3` (super loop) і `lab4` (FreeRTOS).

## Збірка

Потрібні Git, Make і Docker.

```bash
git clone --recurse-submodules https://github.com/Biocideee/SmartLock.git
cd SmartLock
make build
make test
```

`make build` збирає прошивку, `make test` запускає тести на комп'ютері без плати. `make flash` прошиває плату через ST-Link.

У Windows клонуй у папку з коротким шляхом, бо деякі файли мають довгі назви.

## Команда

Сюкало Д.С., Коваль М.В., Непорожній М.О., Колодницький В.С., Собкович Р.С. (група ІО-34)

## Ліцензія QP/C

Прошивка використовує фреймворк QP/C 8.1.6 (Quantum Leaps), submodule `firmware/Middlewares/qpc`, за ліцензією GPLv3 (`GPL-3.0-or-later`).
