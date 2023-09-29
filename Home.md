Welcome to the ecolight wiki!

# How to set up the system:

<img src="https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/blob/master/assets/image/lora32_v1.0_pinmap.jpg" width=60% height=60%>

## Hardware related 
* Buy [supported hardware](https://registry.platformio.org/platforms/platformio/espressif32/boards) like the [LilyGo LoRa32](https://www.lilygo.cc/products/lora32-v1-0-lora-868mhz-915mhz). PlatformIO has a [good datasheet of this board](https://docs.platformio.org/en/latest/boards/espressif32/ttgo-lora32-v1.html)
* Set up the hardware with esp.home: [[hardware-setup]]
* [Install esphome](https://esphome.io/guides/getting_started_command_line.html) on your machine to get the further configuration done. 

> **Note**
> Note that on macOS Docker [can not pass USB devices through](https://github.com/moby/hyperkit/issues/149). You will not be able to flash ESP devices through USB on Mac, all other features will work.


## Aggregator related

* Set up the aggregator
* Bind the hardware to the aggregator

## Dashboard related

