The following sections will explain the structure of the firmware and briefly explain how to replace samples on the ute-8 samplified.

## General firmware structure

The samples played by the module are located in the `drum_samples.h` file that is imported in the firmware via the following statement:

```c
#include "drum_samples.h"
```

The file contains 8 samples. Each of them is a byte array looking like this:


```c
const uint8_t BD[2154] PROGMEM = { 128,128,128,128,127, ... };
```

- `BD`: name of sample used in the firmware.ino file
- `2154`: length of the byte array
- `{ 128,128,128,128,127, ... }`: content of the array

## Replacing Samples

To change the samples all you need to to is exchange the content of the array and adjust the length of the byte array accordingly (this needs to be done in the firmware.ino files as well - just search for the lengths used in the original samples and you can replace them). Coverting your samples can be easily accomplished using the [wav to c library](https://github.com/protongamer/WAVC_Converter) in 8-bit mode. Depending on your samples you need to adjust their loudness before conversion.
