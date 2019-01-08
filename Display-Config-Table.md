Return to [Configuring GUIslice](https://github.com/ImpulseAdventure/GUIslice/wiki/Configuring-GUIslice)

# GUIslice TFT/OLED Display Configuration Table

The following tables provide a mapping between many common displays and the corresponding Arduino IDE libraries to install, along with the GUIslice Example Configuration filename (as found in the [`/configs`](https://github.com/ImpulseAdventure/GUIslice/tree/master/configs) directory).

## Arduino & Compatible Display Configurations
The following displays are intended to support both Arduino and Arduino IDE-compatible devices (such as ESP8266, ESP-32, Cortex-M, STM32, etc.).

### Shields

With shields, the wiring between the microcontroller and the display is hardcoded. Therefore, no additional PIN configurations should be necessary. Please note that many of these GUIslice Example Configurations have not been tested against each shield yet, so some updates are expected to be made in the future. Any user feedback for these would be greatly appreciated.

|  **Manufacturer** | **Model** | **GUIslice Config** | **Resolution** | **Arduino Libs** |
| --- | --- | --- | --- | --- |
|  Adafruit | [2.8“ TFT Touch Shield for Arduino](https://www.adafruit.com/product/376 "2.8“ TFT Touch Shield for Arduino") | *ard-adagfx-tftlcd-simple* | 240x320 | TFTLCD-Library<br/>Adafruit_TouchScreen |
|  Adafruit | [2.8“ TFT Touch Shield for Arduino with Resistive Touch Screen](https://www.adafruit.com/product/1651 "2.8“ TFT Touch Shield for Arduino with Resistive Touch Screen") | ard-adagfx-ili9341-stmpe610 | 240x320 | Adafruit_ILI9341<br/>Adafruit_STMPE610 |
|  Adafruit | [2.8“ TFT Touch Shield for Arduino w/Capacitive Touch](https://www.adafruit.com/product/1947 "2.8“ TFT Touch Shield for Arduino w/Capacitive Touch") | ard-adagfx-ili9341-ft6206 | 240x320 | Adafruit_ILI9341<br/>Adafruit_FT6206_Library |
|  Adafruit | [Adafruit 1.8“ Color TFT Shield w/microSD and Joystick - v 2](https://www.adafruit.com/product/802 "Adafruit 1.8“ Color TFT Shield w/microSD and Joystick - v 2") | ard-adagfx-shld-tft18v2 | 128x160 | Adafruit-ST7735-Library |
|  Adafruit | [TFT FeatherWing - 2.4“ 320x240 Touchscreen For All Feathers](https://www.adafruit.com/product/3315 "TFT FeatherWing - 2.4“ 320x240 Touchscreen For All Feathers") | misc-adagfx-shld-featherwing24 | 240x320 | Adafruit_ILI9341<br/>Adafruit_STMPE610 |
|  Adafruit | [Adafruit TFT FeatherWing - 3.5“ 480x320 Touchscreen for Feathers](https://www.adafruit.com/product/3651 "Adafruit TFT FeatherWing - 3.5“ 480x320 Touchscreen for Feathers") | misc-adagfx-shld-featherwing35 | 320x480 | Adafruit_HX8357_Library<br/>Adafruit_STMPE610 |
|  Adafruit | [Adafruit Mini Color TFT with Joystick FeatherWing](https://www.adafruit.com/product/3321 "Adafruit Mini Color TFT with Joystick FeatherWing") | *ard-adagfx-st7735-notouch* | 160x80 | Adafruit-ST7735-Library |
|  mcufriend | MCUFRIEND 2.4“ TFT shield (UNO/MEGA) | ard-adagfx-mcufriend-notouch | 240x320 | MCUFRIEND_kbv |
|  mcufriend | MCUFRIEND 2.4“ TFT Touch shield (UNO/MEGA) | ard-adagfx-mcufriend-xpt2046 | 240x320 | MCUFRIEND_kbv<br/>XPT2046_Touchscreen |
|  Seeedstudio | [2.8“ TFT Touch Shield v2.0](http://wiki.seeedstudio.com/2.8inch_TFT_Touch_Shield_v2.0/ "2.8“ TFT Touch Shield v2.0") | ard-adagfx-ili9341-simple | 240x320 | *Adafruit_ILI9341<br/>Adafruit_TouchScreen* |
|  TTGO | [TTGO T4 BTC Ticker (ESP32)](https://www.aliexpress.com/item/TTGO-New-BTC-Ticker-ESP32-for-Arduino-Source-Bitcoin-Price-Ticker-Program-4-MB-SPI-Flash/32854502767.html?spm=a2g0s.12269583.0.0.6c0f370adgnbVy "TTGO T4 BTC Ticker (ESP32)") | ttgo-adagfx-ili9341-notouch | 240x320 | Adafruit_ILI9341 |

### Breakout Boards

With breakout boards, the wiring between the microcontroller and the display is up to the user. Therefore, the PIN_* settings in the configuration must be changed to match your setup.

|  **Manufacturer** | **Model** | **GUIslice Config** | **Resolution** | **Arduino Libs** |
|  ------ | ------ | ------ | ------ | ------ |
|  Adafruit | [2.8“ TFT LCD with Touchscreen Breakout Board w/MicroSD Socket - ILI9341](https://www.adafruit.com/product/1770) | *ili9341-simple* | 240x320 | Adafruit_ILI9341<br/>Adafruit_TouchScreen |
|  Adafruit | [2.8“ TFT LCD with Cap Touch Breakout Board w/MicroSD Socket](https://www.adafruit.com/product/2090) | *ili9341-ft6206* | 240x320 | Adafruit_ILI9341<br/>Adafruit_FT6206_Library |
|  Adafruit | [3.5“ TFT 320x480 + Touchscreen Breakout Board w/MicroSD Socket - HXD8357D](https://www.adafruit.com/product/2050) | *hx8357-simple* | 320x480 | Adafruit_HX8357_Library<br/>Adafruit_TouchScreen |
|  Adafruit | [3.2“ TFT LCD with Touchscreen Breakout Board w/MicroSD Socket - ILI9341](https://www.adafruit.com/product/1743) | *ili9341-notouch* | 240x320 | Adafruit_ILI9341<br/>Adafruit_TouchScreen |
|  Adafruit | [1.8“ Color TFT LCD display with MicroSD Card Breakout - ST7735R](https://www.adafruit.com/product/358) | *st7735-notouch* | 128x160 | Adafruit-ST7735-Library |
|  Adafruit | [Adafruit 2.4“ TFT LCD with Touchscreen Breakout w/MicroSD Socket - ILI9341](https://www.adafruit.com/product/2478) | *ili9341-simple* | 240x320 | Adafruit_ILI9341<br/>Adafruit_TouchScreen |
|  Adafruit | [2.2“ 18-bit color TFT LCD display with microSD card breakout](https://www.adafruit.com/product/1480) | *ili9341-notouch* | 240x320 | Adafruit_ILI9341 |
|  Adafruit | [Adafruit 1.44“ Color TFT LCD Display with MicroSD Card breakout - ST7735R](https://www.adafruit.com/product/2088) | *st7735-notouch* | 128x128 | Adafruit-ST7735-Library |
|  Adafruit | [Adafruit 0.96“ 160x80 Color TFT Display w/ MicroSD Card Breakout - ST7735](https://www.adafruit.com/product/3533) | st7735-notouch | 160x80 | Adafruit-ST7735-Library |
|  Adafruit | [Adafruit 1.54“ 240x240 Wide Angle TFT LCD Display with MicroSD - ST7789](https://www.adafruit.com/product/3787) | st7735-notouch | 240x240 | Adafruit-ST7735-Library |
|  Adafruit | [2.8“ 18-bit color TFT LCD with touchscreen breakout board - ILI9325](https://www.adafruit.com/product/335) | *tftlcd-simple* | 240x320 | TFTLCD-Library<br/>Adafruit_TouchScreen |
|   |  |  |  |  |
|  Adafruit/SHARP | [Adafruit SHARP Memory Display Breakout - 1.3“ 168x144 Monochrome](https://www.adafruit.com/product/3502) |  | 168x144 |  |
|  Adafruit/SHARP | SHARP Memory Display Breakout - 1.3“ 96x96 Silver Monochrome |  | 96x96 |  |
|  Adafruit | [Adafruit 1.54“ Tri-Color eInk / ePaper Display with SRAM - Red Black White](https://www.adafruit.com/product/3625) |  | 152x152 |  |
|   |  |  |  |  |
|   |  |  |  |  |
|  Adafruit | [Monochrome 0.96“ 128x64 OLED graphic display](https://www.adafruit.com/product/326) | ssd1306-notouch | 128x64 | Adafruit_SSD1306 |
|  Adafruit | [Monochrome 1.3“ 128x64 OLED graphic display](https://www.adafruit.com/product/938) | ssd1306-notouch | 128x64 | Adafruit_SSD1306 |
|  Adafruit | [Monochrome 128x32 SPI OLED graphic display](https://www.adafruit.com/product/661) | ssd1306-notouch | 128x32 | Adafruit_SSD1306 |
|  Adafruit | [Monochrome 128x32 I2C OLED graphic display](https://www.adafruit.com/product/931) | ssd1306-notouch | 128x32 | Adafruit_SSD1306 |
|  Adafruit | [OLED Breakout Board - 16-bit Color 1.5“ w/microSD holder](https://www.adafruit.com/product/1431) | ssd1351-notouch | 128x128 | Adafruit-SSD1351-Library |
|  Adafruit | [OLED Breakout Board - 16-bit Color 0.96“ w/microSD holder](https://www.adafruit.com/product/684) | ssd1331-notouch | 96x64 | Adafruit-SSD1331-OLED-Driver-Library-for-Arduino |
|  Adafruit | [OLED Breakout Board - 16-bit Color 1.27“ w/microSD holder](https://www.adafruit.com/product/1673) | ssd1351-notouch | 128x96 | Adafruit-SSD1351-Library |
|  Adafruit | [Monochrome 2.42“ 128x64 OLED Graphic Display Module Kit](https://www.adafruit.com/product/2719) | ssd1305-notouch | 128x64 | Adafruit_SSD1305_Library |
|  Adafruit | [Monochrome 1.54“ 128x64 OLED Graphic Display Module Kit](https://www.adafruit.com/product/2720) | ssd1305-notouch | 128x64 | Adafruit_SSD1305_Library |
|  Adafruit | [Monochrome 2.7“ 128x64 OLED Graphic Display Module Kit](https://www.adafruit.com/product/2674) | ssd1325-notouch | 128x64 | Adafruit_SSD1325_Library |
|  Adafruit | [Monochrome 2.3“ 128x32 OLED Graphic Display Module Kit](https://www.adafruit.com/product/2675) | ssd1305-notouch | 128x32 | Adafriut_SSD1305_Library |
|   |  |  |  |  |
|  Adafruit/Nokia | [Nokia 5110/3310 monochrome LCD + extras](https://www.adafruit.com/product/338) | *pcd8544-notouch* | 84x84 | Adafruit-PCD8544-Nokia-5110-LCD-library |

## Raspberry Pi Display Configurations
...