# Color Maps

A `ColorMap` is a container that contains Minecraft map color <-> RGB color mappings.

## Usage

```java
boolean latest = false;
final ColorMap cm = latest
        ? ColorMaps.latest()    // Get a color map for the latest Minecraft version
        : ColorMaps.current();  // Get a color map for the currently running Minecraft version
cm.rgbToMapColor(0, 255, 0);         // 0, 255, 0  ->  30
cm.rgbToMapColor(0x00, 0xAF, 0xFE);  // 0x00AFFE   ->  125
cm.mapColorToRgb((byte) 118);        // 118        ->  25, 25, 25
cm.mapColorToRgb((byte) 16);         // 16         ->  180, 0, 0

// Please keep in mind:
// ColorMap#rgbToMapColor() does not cache the result, it will always calculate 
// the best matching color again (which is very expensive)
// Use the ColorCache for rgbToMapColor operations
```