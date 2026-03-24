**State Machine UI:**

A simple mealy machine was used due to its atomic nature, as I believe that this is a deterministic way to navigate through UI, in conjunction with the custom typedef `menu_screen`.

** MiniMP3 Module **

The MiniMP3 module was preferred over the STM's own SpiritMP3Decoder as I had a lot of trouble in setting up the latter decoder. The MiniMP3 module was also very small

** Visual Studio Code vs STM32CubeIDE **
Better styling support, and there was the extension to support building and debugging natively on the device