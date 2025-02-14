# This wiki page is for version: V:1.1.0

# Inline Events

## Note for Quilt Users
Out of all mod loaders, Quilt is the slowest to run its mod main entrypoint. Because of this, Mixson events are not
guaranteed to be registered in time for the beginning of resource processing. Mixson provides an entrypoint exclusive to
the quilted version which runs at the proper time: `MixsonEntrypoint`. To declare the entrypoint, add the class to a
`mixson` list in the `entrypoints` section of the `quilt.mod.json`.
```json
{
  "quilt_loader": {
    ...
    "entrypoints": {
      "mixson": "path.to.the.Class"
    },
    ...
}
```
The interface `MixsonEntrypoint` can then be used as an early loading spot for inline Mixson event registration.
Below is an example entrypoint:
```java
public class TestModInitializer implements MixsonInitializer {

    @Override
    public void onInitialize(ModContainer mod) {
        // Register events here
    }
}

```

## Registering an Event

There are three methods for registering simple events:
```java
UUID registerEvent(int priority, String resourceId, String eventName, MixsonEvent<JsonElement> event, ResourceReference... references)

UUID registerEvent(int priority, String resourceId, String eventName, MixsonEvent<JsonElement> event, boolean silentlyFail, ResourceReference... references)

<T> UUID registerEvent(MixsonCodec<T> codec, int priority, String resourceId, String eventName, MixsonEvent<T> event, boolean silentlyFail, ResourceReference... references)
```
Note that the third method is intended for custom resource type handling. For more details, see page "MixsonCodecs".

The `resourceId` is the resource the event will be operating on. This supports wildcard modifiers.

The registration methods return a `UUID` which is the internal identifier for the event. This id can be used for removing
the event if desired.

### Example

Below is an example event that changes the texture on the diamond chestplate to that of the netherite chestplate:
```java
Mixson.registerModificationEvent(
        "models/item/diamond_chestplate",
        "test event",
        (context) -> { // EventContext<JsonElement>
            JsonElement elem = context.getFile();
            JsonObject textures = elem.getAsJsonObject().getAsJsonObject("textures");
            textures.addProperty("layer0", "minecraft:item/netherite_chestplate");
        }
);
```
