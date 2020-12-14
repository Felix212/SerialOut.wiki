# Tutorial
## Prerequisite
* [ESP32](https://de.aliexpress.com/item/32864722159.html?spm=a2g0o.productlist.0.0.371e745aFcmTeV&algo_pvid=c8100ba5-8a63-4556-b974-6514c63906a8&algo_expid=c8100ba5-8a63-4556-b974-6514c63906a8-0&btsid=0b0a0ae216079713294397856e06c7&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) ESP-32 38PIN version, but all versions should work. 
* [WS2812B LED strip](https://www.amazon.com/HJHX-Individually-Addressable-Flexible-Non-Waterproof/dp/B078S6Z9KG/ref=sr_1_8?dchild=1&keywords=ws2812&qid=1607969914&sr=8-8) I used fastLED to controll the strip. You can use every [Strip supported by FastLED](https://github.com/FastLED/FastLED#supported-led-chipsets) I have tested the WS2811 and WS2812B
* [3 Jumper Wires male to female ](https://www.amazon.com/Foxnovo-Breadboard-Jumper-Wires-Female/dp/B00PBZMN7C/ref=sr_1_6?dchild=1&keywords=male+to+female+jumper+wires&qid=1607970184&sr=8-6) (maybe you find a another option doesnt include 40 cabels at once)

Connect the strip to ESP32
* Green Data (GPIO 12) (G12)
* Red 5v
* White GND


<img src="https://user-images.githubusercontent.com/28777742/102122982-9433fd00-3e46-11eb-940f-3ab3d7bc502c.jpg" width="1000" />

You can power the strip without external power, but it wont shine so bright. If you use external power you have to disconnect the 5v pin. There should be [2 extra cables](https://user-images.githubusercontent.com/28777742/102140728-fb11e000-3e5f-11eb-9415-44c402d3491f.jpg) to power the strip.   Make sure that GND is still connected to the controller.
At last connect the controller to your pc via usb. If the controller showes up in device manager (Silicon Lab CP210x USB to UART Bridge), you can continue with flashing.

***
## Flashing the controller
There are 2 methods of flashing. 

**Some ESP32 boards require you to hold the boot button (to the right of the USB port) for a few seconds, while flashing!**
### Use compiled binary from [latest release](https://github.com/Felix212/SerialOut/releases)
**The binary only works for WS2812B strips. If you use another strip, you have to compile your own binary**
Use [https://github.com/esphome/esphome-flasher/releases](esphome-flasher) to upload the binary. The flash is complete, when the strip flashes red, green and blue for half a second. 
### Compile your own binary 
1. Download and install the free [Visual Studio Code](https://code.visualstudio.com/) by Microsoft.
2. Open VS Code and go to the Extensions manager (the icon with the stacked blocks in the left bar)
3. Search for `platformio ide` and install the PlatformIO extension
4. Clone the repository
5. Go to `File -> Open Folder` and open the root Esp32Light folder (the one that contains `platformio.ini`)

PlatformIO downloads all dependencies automatically. After a minute everything should be ready. 
Next open `src/main.hpp` and edit the setup section to your needs.
```
//SETUP
#define NUM_LEDS 150  //amount of leds
#define LEDTYPE WS2812B 
#define DATA_PIN 12 
#define POWERLIMIT 4500 //in milliwatts 

// led strip is split into different sections.
#define LEDSTART 0 
#define LEDSPLIT1 24 // RingLaser # LEDSTART --- LEDSPLIT1
#define LEDSPLIT2 48 // LeftLaser # LEDSPLIT1 --- LEDSPLIT2
#define LEDSPLIT3 60 // Centerlight # etc.
#define LEDSPLIT4 87 // Backtoplight
#define LEDSPLIT5 99 // Centerlight
#define LEDSPLIT6 120 // RightLaser
#define LEDEND 150 // RingLaser

//SETUP END
```
Ledtype names can be found here [FastLED github](https://github.com/FastLED/FastLED/blob/master/src/FastLED.h#L70). 
If you change the amount of leds, you also have to adjust the led splitpoints. The strip is split into 7 regions. Those regions represent different light groups in the game. Upload the code by clicking the right arrow at the bottom left. (PlatformIO: Upload) or use the platformIO tab on the left. If you are stuck at `Connecting....__`, hold down the boot button.

## Beat Saber configuration 
1. Download the [latest](https://github.com/Felix212/SerialOut/releases) zip
2. Extract the zip in Beat Saber root folder. `\steam\steamapps\common\Beat Saber`
3. Boot up the game and enable the `mod setting -> SerialOut`. Set your COM port and baudrate to 250000.
4. Enjoy light shows

dm me on Discord for bugs or help `Felix#3750`