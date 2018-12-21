# GUIslice TFT/OLED Display Configuration Table

The following tables provide a mapping between many common displays and the corresponding Arduino IDE libraries to install, along with the GUIslice Example Configuration filename (as found in the /configs directory).

## Arduino Display Configurations
To determine the filename of the corresponding GUIslice Example Config, `ard-adagfx-` is inserted ahead of the *GUIslice Config* values shown below. For example, `ard-adagfx-ili9341-stmpe610.h`.

|  **Manufacturer** | **Model** | **GUIslice Config** | **Resolution** | **Arduino Libs** |
|  ------ | ------ | ------ | ------ | ------ |
|  Adafruit | [2.8“ TFT Touch Shield for Arduino](https://www.adafruit.com/product/376) | *tftlcd-simple* | 240x320 | TFTLCD-Library<br/>Adafruit_TouchScreen |
|  Adafruit | [2.8“ TFT Touch Shield for Arduino with Resistive Touch Screen](https://www.adafruit.com/product/1651) | ili9341-stmpe610 | 240x320 | Adafruit_ILI9341<br/>Adafruit_STMPE610 |
|  Adafruit | [2.8“ TFT LCD with Touchscreen Breakout Board w/MicroSD Socket - ILI9341](https://www.adafruit.com/product/1770) | *ili9341-simple* | 240x320 | Adafruit_ILI9341<br/>Adafruit_TouchScreen |
|  Adafruit | [2.8“ TFT LCD with Cap Touch Breakout Board w/MicroSD Socket](https://www.adafruit.com/product/2090) | *ili9341-ft6206* | 240x320 | Adafruit_ILI9341<br/>Adafruit_FT6206_Library |
|  Adafruit | [2.8“ TFT Touch Shield for Arduino w/Capacitive Touch](https://www.adafruit.com/product/1947) | ili9341-ft6206 | 240x320 | Adafruit_ILI9341<br/>Adafruit_FT6206_Library |
|  Adafruit | [Adafruit 1.8“ Color TFT Shield w/microSD and Joystick - v 2](https://www.adafruit.com/product/802) | st7735-notouch | 128x160 | Adafruit-ST7735-Library |
|  Adafruit | [TFT FeatherWing - 2.4“ 320x240 Touchscreen For All Feathers](https://www.adafruit.com/product/3315) | feather_ili9341-stmpe610 | 240x320 | Adafruit_ILI9341<br/>Adafruit_STMPE610 |
|  Adafruit | [Adafruit TFT FeatherWing - 3.5“ 480x320 Touchscreen for Feathers](https://www.adafruit.com/product/3651) | feather_hx8357-stmpe610 | 320x480 | Adafruit_HX8357_Library<br/>Adafruit_STMPE610 |
|  Adafruit | [Adafruit Mini Color TFT with Joystick FeatherWing](https://www.adafruit.com/product/3321) | *st7735-notouch* | 160x80 | Adafruit-ST7735-Library |
|  Adafruit | [3.5“ TFT 320x480 + Touchscreen Breakout Board w/MicroSD Socket - HXD8357D](https://www.adafruit.com/product/2050) | *hx8357-simple* | 320x480 | Adafruit_HX8357_Library<br/>Adafruit_TouchScreen |
|  Adafruit | [3.2“ TFT LCD with Touchscreen Breakout Board w/MicroSD Socket - ILI9341](https://www.adafruit.com/product/1743) | *ili9341-notouch* | 240x320 | Adafruit_ILI9341<br/>Adafruit_TouchScreen |
|  Adafruit | [1.8“ Color TFT LCD display with MicroSD Card Breakout - ST7735R](https://www.adafruit.com/product/358) | *st7735-notouch* | 128x160 | Adafruit-ST7735-Library |
|  Adafruit | [Adafruit 2.4“ TFT LCD with Touchscreen Breakout w/MicroSD Socket - ILI9341](https://www.adafruit.com/product/2478) | *ili9341-simple* | 240x320 | Adafruit_ILI9341<br/>Adafruit_TouchScreen |
|  Adafruit | [2.2“ 18-bit color TFT LCD display with microSD card breakout](https://www.adafruit.com/product/1480) | *ili9341-notouch* | 240x320 | Adafruit_ILI9341 |
|  Adafruit | [Adafruit 1.44“ Color TFT LCD Display with MicroSD Card breakout - ST7735R](https://www.adafruit.com/product/2088) | *st7735-notouch* | 128x128 | Adafruit-ST7735-Library |
|   |  |  |  |  |
|  Adafruit | [Adafruit 0.96“ 160x80 Color TFT Display w/ MicroSD Card Breakout - ST7735](https://www.adafruit.com/product/3533) | st7735-notouch | 160x80 | Adafruit-ST7735-Library |
|  Adafruit | [Adafruit 1.54“ 240x240 Wide Angle TFT LCD Display with MicroSD - ST7789](https://www.adafruit.com/product/3787) | st7735-notouch | 240x240 | Adafruit-ST7735-Library |
|  Adafruit | [2.2“ 18-bit color TFT LCD display with microSD card breakout - HX8340BN](https://www.adafruit.com/product/797) | *hx8340-notouch* | 220x176 | Adafruit-HX8340B |
|  Adafruit | [2.8“ 18-bit color TFT LCD with touchscreen breakout board - ILI9325](https://www.adafruit.com/product/335) | *tftlcd-simple* | 240x320 | TFTLCD-Library<br/>Adafruit_TouchScreen |
|   |  |  |  |  |
|  mcufriend | MCUFRIEND 2.8“ UNO shield | mcufriend-notouch | 240x320 | MCUFRIEND_kbv |
|  mcufriend | MCUFRIEND 2.8“ UNO shield with resistive touch | mcufriend-xpt2046 | 240x320 | MCUFRIEND_kbv<br/>XPT2046_Touchscreen |
|   |  |  |  |  |
|  Adafruit/SHARP | [Adafruit SHARP Memory Display Breakout - 1.3“ 168x144 Monochrome](https://www.adafruit.com/product/3502) |  | 168x144 |  |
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