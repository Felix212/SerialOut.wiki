## Light data

Each light data message consists of 2 bytes. First byte lightevent, Second byte colordata. 

The lightevent contains lightgroup and eventtype.

| lightgroup        | value |
| ------------- | --- |
| Backtoplaser     | 0 |
| Ringlaser       | 1 |
| Leftlaser  | 2 |
| Rightlaser | 3 |
| Centerlight | 4 |
| Leftlaserspeed | 12 |
| Rightlaserspeed | 13 |

| eventtype| value |
| ------------- | --- |
| Light_Off| 0 |
| Right_Color_On| 1 |
| Right_Color_Flash| 2 |
| Right_Color_Fade | 3 |
| Left_Color_On| 5 |
| Left_Color_Flash| 6 |
| Left_Color_Fade| 7 |

The lightevent byte is split in half. First 4 bits contain eventtype, last 4 bits contain lightgroup.

Convert example

```
byte serialbuffer[];
message.lightgroup = (serialbuffer[0] >> 4);
message.eventtype = (msgserialbuffer0] & 15);
```

The colordata bytes is also splited. 0-1 bits blue, 2-3-4 bits green, 5-6-7 bits red.

Convert example

```
byte serialbuffer[];
message.color.r = (serialbuffer[1] >> 5) * 32;
message.color.g = ((serialbuffer[1] & 28) >> 2) * 32;
message.color.b = (serialbuffer[1] & 3) * 64;
```


## Light setupevent

All lightevents above value 251 are setup events.

| lightevent byte |  color byte |
| --- | --- |
| 255(chroma) | 1 (enable chroma) |
| 255(chroma) | 0 (disable chroma) |
| 253(set left color) | color RGB data |
| 254(set right color) | color RGB data |
| 252(turn off all lights) | not used |

The mod sends chroma event and color setup events everytime a level begins.
Turn off event is send when you exit a level.

## Chroma behaviour

You have to apply custom colors, when chroma is enabled. Be aware that you still receive eventtype data, but you have execute it with custom color. Reuse the current color of the lightgroup, if color byte equals 0. Chroma legacy events only contain lightgroup and no eventtype. Only color change is applied. Eventtype equals unused value 10 in this case. 

Happy coding.
