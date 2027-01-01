# Мигалка на STM32G030F6 с STM32CubeMX и HAL

[Перенос мигалки с STM32F1 на G0](https://bakineugene.github.io/blog/2025-12-14-Stm32/) — статья с видео о том, что пришлось поменять при переносе [проекта для STM32F103C6](https://github.com/bakineugene/stm32-f1-cubemx-hal-blink) на STM32G030F6.

В [основном цикле](src/main.c) светодиод мигает то медленнее, то быстрее. После каждого переключения задержка меняется с шагом 10 мс. Микроконтроллер работает от внутреннего генератора HSI.

## Куда подключить светодиод

При сборке через Makefile прошивка переключает **PA8**. В файле STM32CubeMX [blink_g.ioc](blink_g.ioc) выходом выбран **PA7**.

Если хотите использовать встроенный светодиод, сверьтесь со схемой своей платы. Для другого вывода в `src/main.c` поменяйте настройки в `MX_GPIO_Init()` и оба вызова `HAL_GPIO_WritePin()` в основном цикле. Если меняется и порт, включите его тактирование. При повторной генерации проекта в CubeMX выберите тот же вывод в `blink_g.ioc`.

## Сборка

Понадобятся Git, GNU Make и Arm GNU Toolchain с `arm-none-eabi-gcc`, Binutils и newlib-nano. Устанавливать STM32CubeMX для сборки не нужно.

CMSIS-Core, файлы для STM32G0 и драйверы HAL подключены как сабмодули. В [.gitmodules](.gitmodules) указаны SSH-адреса. Следующие команды скачивают проект и зависимости по HTTPS без настройки SSH-ключей.

```sh
git clone https://github.com/bakineugene/stm32-g0-cubemx-hal-blink.git
cd stm32-g0-cubemx-hal-blink
git -c url.https://github.com/.insteadOf=git@github.com: submodule update --init
make -j4
```

[Makefile](Makefile) берёт стартовый файл `startup_stm32g030xx.s` из сабмодуля `cmsis`, а скрипт линкера [STM32G030XX_FLASH.ld](STM32G030XX_FLASH.ld) — из корня проекта.

В каталоге `build/` появятся `blink_g.elf`, `blink_g.hex` и `blink_g.bin`. При сборке с GCC 13.2.1 и оптимизацией `-Og` размер `blink_g.bin` составил 3976 байт. Для очистки каталога сборки выполните `make clean`.

## Прошивка через ST-Link V2

Подключите программатор к плате по SWD. Для записи и проверки прошивки через OpenOCD выполните команду

```sh
make flash
```

Если OpenOCD не находит `interface/stlink-v2.cfg`, после сборки можно указать общий конфигурационный файл ST-Link.

```sh
openocd -f interface/stlink.cfg -f target/stm32g0x.cfg \
  -c "program build/blink_g.bin verify reset exit 0x08000000"
```
