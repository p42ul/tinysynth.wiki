Tinysynth started as a project for a [class on music and audio](https://www.music.mcgill.ca/~gary/307/index.html) at McGill University, winter 2022.

I chose the [TinyPico](https://www.tinypico.com/), which is an ESP32-based microprocessor, because the chip was being used for numerous projects in my lab, [IDMIL](http://idmil.org), including the [t-Stick](https://github.com/idmil/t-stick). From there, I knew that I wanted to create a synthesizer that took advantage of the ESP32's wireless capabilities, either via WiFi or Bluetooth.

I originally wrote tinysynth in [Micropython](https://micropython.org/), but I found that the audio synthesis algorithms I had implemented ran too slowly to deliver the requisite throughput at a sample rate of 16KHz.

From there, I explored my options. I had been doing some programming in the [Synthesis Toolkit](https://ccrma.stanford.edu/software/stk/) (STK) for my class, and found that Phil Schatzmann had ported the STK to [Arduino](https://github.com/pschatzmann/Arduino-STK).

I did some initial tests using some example code and the ESP32's built-in DACs, of which it has two that run at 8 bits. The results were encouraging enough for me to continue on and buy an external DAC.

The ESP32 and Arduino STK libraries support output in the [I2S format](https://en.wikipedia.org/wiki/I%C2%B2S), which is a standard for digital audio. This made selecting an external DAC simple enough: all I had to do was find one that could decode I2S.

[Adafruit](https://www.adafruit.com/) is a favorite electronics supplier of mine because of their user-friendly tutorials and down-to-earth writing style. Luckily they had an I2S decoder in stock, the [UDA1334A breakout](https://www.adafruit.com/product/3678).

Using the provided wiring guide, I connected the ESP32 and the UDA1334A on a breadboard. Here's a picture of what it looked like:

![the tinysynth on a breadboard](https://github.com/p42ul/tinysynth/raw/main/images/board.jpg)

The code is written in C++. I also chose to use [PlatformIO](https://platformio.org/) for code and dependency management. I had been doing some coding in PlatformIO for the [t-Stick](https://github.com/idmil/t-stick) project, which recently switched from Arduino to PlatformIO. I find that it greatly simplifies the process of managing Arduino library dependencies, though you might have different needs depending on your project.

I'm currently using pins 25, 33, and 32 for the "word select" "serial data" and "clock" respectively (these are all standard I2S outputs). The relevant code is here:
```
  config.pin_ws = 25;
  config.pin_data = 33;
  config.pin_bck = 32;
```
If you wire your tinysynth differently, you'll also need to change this pin configuration.

The STK supports a number of synthesis algorithms, but for my prototype, I selected the [Clarinet](https://ccrma.stanford.edu/software/stk/classstk_1_1Clarinet.html) class, which is a physical modeling synth. I'm using a Voicer object to combine four Clarinet voices into a polyphonic synthesizer.

The tinysynth currently uses Bluetooth Low Energy (BLE) as its control mechanism. This decision came after I experimented with using WiFi, which proved too slow to do in parallel with the audio processing. BLE is fast enough and resource-light enough to do in parallel. I haven't experimented with upping the number of voices yet, but you may find that you can increase the number of voices yourself.

One current issue is that sometimes voices will get stuck on until you play four new notes. I believe this is caused by the MIDI "note off" messages getting stuck somewhere in the pipeline, though I'm not sure if this is the fault of BLE, my code, or the Bluetooth piano app I'm using.

My current phone is an iPhone 13 mini. I'm using the the [KORG Bluetooth Connect App](https://apps.apple.com/us/app/bluetooth-midi-connect/id1108321791) and a generic MIDI keyboard app. The tinysynth shows up as a BLE device in the Bluetooth Connect interface with no issues!

In the future, I'd like to fix the issue with stuck notes, do some more sophisticated benchmarking of the code so I can increase the number of voices, make the synth respond to MIDI CC messages (like filter cutoff, harmonics, etc.), and experiment with different synthesis algorithms.