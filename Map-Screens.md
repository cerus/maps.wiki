# Map Screens

A `MapScreen` is basically an array of `ClientsideMap`s sitting on item frames.

<img src="https://user-images.githubusercontent.com/46848982/187548882-638fd7d3-bd9d-4104-8f6b-924b525cf110.png" alt="Image of a map screen" width="300px" />

## Usage

```java
// Get screen
MapScreen screen = MapScreenRegistry.getScreen(69);
screen.useFastGraphics(true); // Use "FastMapScreenGraphics" instead of "MapScreenGraphics"
                              // Warning: This will clear the buffer, only call this once

// Get graphics and draw white rect
MapGraphics<?, ?> graphics = screen.getGraphics();
graphics.fillComplete(ColorCache.rgbToMap(255, 0, 0));
graphics.fillRect(5, 5, graphics.getWidth()-10, graphics.getHeight()-10, ColorCache.rgbToMap(255, 255, 255), 1f);

// Send maps to players
Player[] audience = new Player[]{ Bukkit.getPlayer("Notch"), Bukkit.getPlayer("Cerus_") };
screen.spawnFrames(audience); // Spawn item frames
screen.sendMaps(true, audience); // Send maps
```