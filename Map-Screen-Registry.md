# Map Screen Registry

> **Note**: This class is part of the `plugin` module.

The `MapScreenRegistry` acts as a registry for all created `MapScreen`s. You can use the registry to retrieve `MapScreen`s.

## Usage

```java
// Get screen with id 123
MapScreen screen = MapScreenRegistry.getScreen(123);
// Get all screens
Collection<MapScreen> screens = MapScreenRegistry.getScreens();
```