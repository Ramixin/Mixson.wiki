# This wiki page is for version: V:0.1.4

## Supported MC Versions

| MC Version      | Quilt Version    | Fabric Version    | NeoForge Version     |
|-----------------|------------------|-------------------|----------------------|
| 1.21.4          | ✅ `v0.1.4-quilt` | ✅ `v0.1.4-fabric` | ✅ `v0.1.4-neoforge`  |
| 1.21.1 - 1.21.3 | ✅ `v0.1.4-quilt` | ✅ `v0.1.4-fabric` | ✅  `v0.1.4-neoforge` |
| 1.21            | ✅ `v0.1.4-quilt` | ✅ `v0.1.4-fabric` | ❌  Incompatible      |
| 1.20 - 1.20.6   | ✅ `v0.1.4-quilt` | ❌  Incompatible   | ❌  Incompatible      |
| < 1.20          | ❌  Incompatible  | ❌  Incompatible   | ❌  Incompatible      |

Note that the fourth number in the versioning X.X.X.X, if present, is loader-specific.
That means no new content was added, and the new version was just a hotfix for that branch of the repo.

## Notes on specific Loaders

### Fabric

There are no notes for fabric users.

### NeoForge

This wiki was written using the Yarn mappings for Fabric. Please see the section "Notes on Code Snippets."

### Quilt

As stated in the NeoForge section above, this wiki was written with the Yarn mappings, so please see the section "Notes on Code Snippets."
Also, due to how slow Quilt is to load their entrypoints, Mixson events should not be registered in the `ModInitializer` entrypoint. Instead,
Mixson provides an entrypoint through the interface `MixsonInitializer` which runs at the proper time.

Example entrypoint:
```java
public class TestModInitializer implements MixsonInitializer {

    @Override
    public void onInitialize(ModContainer mod) {
        // Register events here
    }
}

```
Note that there is nothing special about this entrypoint other than its timing, so anything can be used in this entrypoint for early loading

These entrypoints are put in the `quilt.mod.json` like any other:
```json
{
  "schema_version": 1,
  "quilt_loader": {
    ...
    "entrypoints": {
      "mixson": "net.ramixin.mixson.TestModInitializer"
    },
    ...
}
```

## Notes on the Format of the Wiki Page

This page is designed to inform the user about how to use Mixson, not to hit a word limit. Parameters and other features are not re-explained in each section. It is highly suggested to read the entire wiki page up to your desired section to fully understand the scope of it. The wiki page will also always reflect the features of the most recent release. If the user wishes to use an older version, refer to the changelog to see what features are not available.

## Notes on Code Snippets

This wiki was written using the Yarn mappings for Fabric. All entries are still valid for NeoForge, but need slight translations instead of direct copy and pasting.

Here are some notable translations:
| Yarn Name         | Parchment Name            |
|-------------------|---------------------------|
| `Identifier`      | `ResourceLocation`        |
| `.ofVanilla()`    | `.withDefaultNamespace()` |
| `.of()`           | `.parse()`                |

## Table of Contents
- [How Events Are Handled](https://github.com/Ramixin/Mixson/wiki#how-events-are-handled)
    - [Priority](https://github.com/Ramixin/Mixson/wiki#priority)
- [Registering a Modification Event](https://github.com/Ramixin/Mixson/wiki#registering-a-modification-event)
    - [Example](https://github.com/Ramixin/Mixson/wiki#modification-example)
- [Error Handling](https://github.com/Ramixin/Mixson/wiki#error-handling)
- [Registering an Advanced Modification Event](https://github.com/Ramixin/Mixson/wiki#registering-an-advanced-modification-event)
    - [Example](https://github.com/Ramixin/Mixson/wiki#advanced-modification-example)
- [Using ordinals](https://github.com/Ramixin/Mixson/wiki#using-ordinals)
- [Registering a Creation Event](https://github.com/Ramixin/Mixson/wiki#registering-a-creation-event)
    - [Example](https://github.com/Ramixin/Mixson/wiki#creation-example)
- [Registering an Advanced Creation Event](https://github.com/Ramixin/Mixson/wiki#registering-an-advanced-creation-event)
    - [Example](https://github.com/Ramixin/Mixson/wiki#advanced-creation-example)
- [Registering a Deletion Event](https://github.com/Ramixin/Mixson/wiki#registering-a-deletion-event)
    - [Example](https://github.com/Ramixin/Mixson/wiki#deletion-example)
- [Registering an Advanced Deletion Event](https://github.com/Ramixin/Mixson/wiki#registering-an-advanced-deletion-event)
    - [Example](https://github.com/Ramixin/Mixson/wiki#advanced-deletion-example)
- [Removing Events](https://github.com/Ramixin/Mixson/wiki#removing-events)
- [Debugging](https://github.com/Ramixin/Mixson/wiki#debugging)
- [Changelog](https://github.com/Ramixin/Mixson/wiki#changelog)

---

## How Events Are Handled

Unlike Mixins, Mixson events are only run when the given resource the event is targeting is being loaded. Examples of those times would be on world load, on /reload, and on F3+T. This means that events are not necessarily run in the order they are defined if they are for different resource locations (Ex. 'models/item/crossbow' and 'enchantment/multishot').

### Priority
Each event has a priority value to specify how early in the resource type loading the event should be run. The default priority is `1000` and is represented as an `int`. Events with a lower priority value will be run before events with a higher priority value.


## Registering a Modification Event

All methods for registering Mixson events are found in the `Mixson` class. Simple events leverage the `ModificationEvent` functional interface which is defined as below:
```java
public interface ModificationEvent extends MixsonEventTypes.Modification {

    @NotNull JsonElement run(JsonElement elem);

}
```
All types of events provided by Mixson extend the `MixsonEventTypes.BaseEvent` interface. That tidbit is important later. The `run` method will provide the `JsonElement` of the requested Resource. The event is expected to return the *provided* resource with the modifications made. If the modifications causes the file to be malformed in the eyes of Minecraft, the event will throw a `MixsonError`.

There are three methods for registering simple events:
```java
    void registerModificationEvent(Identifier resourceId, Identifier eventId, ModificationEvent event)

    void registerModificationEvent(int priority, Identifier resourceId, Identifier eventId, ModificationEvent event)

    void registerModificationEvent(int priority, Identifier resourceId, Identifier eventId, AdvancedModificationEvent event, boolean failSilently)
```
The `priority` determines when the event will be processed while resources are being loaded. See the "Priority" section.

The `resourceId` is the identifier of the json file to be modified. Do *not* include the ".json" at the end. (Ex. the crossbow item model would be `Identifier.of("minecraft", "items/crossbow")`)

The `eventId` is the identifier used to differentiate which event threw an exception in the case that the event failed. Mixson does *not* check if multiple events have the same identifier. However, having multiple of the same ids is heavily discouraged for readability and the programmer's sanity.

The `event` is an instance of the `ModificationEvent` to apply the desired modifications.

The `failSilently` is used to handle what happens when an event fails. See the "Error Handling" section.

### Modification Example

Below is an example event that changes the texture on the diamond chestplate to that of the netherite chestplate:
```java
Mixson.registerModificationEvent(
        Identifier.ofVanilla("models/item/diamond_chestplate"),
        Identifier.of("modid", "testevent"),
        (elem) -> {
            elem.getAsJsonObject().getAsJsonObject("textures").addProperty("layer0", "minecraft:item/netherite_chestplate");
            return elem;
        }
);
```

## Error Handling
By default, Mixson will deadlock the game in the middle of reloading the resources when an event fails. The failure message will match the pattern below:
```
Failed to modify json file 'minecraft:file/path' with event 'modid:eventid'
```
This message will be followed by the full error stack trace as well as the exception and message that causes the event failure.

However, the error can be sent to the log without the exception if the event was registered with the `failSilently` parameter set to true. Note that this will only work if the error is in the application of the modification. If the modification causes MC to fail decoding the file, an error will still be thrown.

## Registering an Advanced Modification Event

Advanced Events leverage the referencing system so that other resources can be a part of the modification of another. One example of this would be an event that references the diamond chestplate for modifying the netherite chestplate. If the event copies the 'textures' properties from the reference, even if the diamond chestplate model is changed, the netherite chestplate will be an exact copy.

To begin, the `AdvancedModificationEvent` interface is defined as follows:
```java
public interface AdvancedModificationEvent extends MixsonEventTypes.Modification {

    @NotNull JsonElement run(JsonElement elem, HashMap<Identifier, BuiltResourceReference> references);

}
```
The `AdvancedModificationEvent` provides a hashmap with all references the event was defined to carry.

`BuiltResourceReference`s have one method made available to the user:
```java
    JsonElement consume()
```
This method will provide a copy of the referenced resource. Note that modifying the reference *will not* modify the resource. Also note that the `BuiltResourceReference` discards the reference value once the method is called, and it is only replenished on the next reload cycle. If the method is called before the reference was provided the resource, the method will throw a `MixsonError`. An event can also have references to the same file it is attempting to change.

There is only one method for registering advanced modification events:
```java
    void registerModificationEvent(int priority, Identifier resourceId, Identifier eventId, AdvancedModificationEvent event, boolean silentlyFail, ResourceReference... references)
```
`ResourceReference` is a public record for the user to instantiate when wanting to create a reference for their event. The definition is as follows:
```java
record ResourceReference(int priority, Identifier resourceId, Identifier referenceId) {}
```

The `priority` acts just as the priority does for a normal event. **The priority of a reference MUST be less than the event's. If not, the reference will always fail**.

The `resourceId` is the identifier for the resource that is to be referenced.

The `referenceId` is the identifier used to get the `BuiltResourceReference` during the event's lifetime. It is also used for the error message in the case that the reference fails. **If multiple references have the same id, they will overwrite one another**.

### Advanced Modification Example

Below is an example of an event that copies the texture from the diamond chestplate item model to the netherite chestplate item model:
```java
Identifier referenceId = Identifier.of("testmod", "testreference");

Mixson.registerModificationEvent(
        Mixson.DEFAULT_PRIORITY,
        Identifier.ofVanilla("models/item/netherite_chestplate"),
        Identifier.of(MOD_ID, "testevent"),
        (elem, references) -> {
            JsonElement diamond_chestplate_model = references.get(referenceId).consume();
            elem.getAsJsonObject().add("textures", diamond_chestplate_model.getAsJsonObject().get("textures"));
            return elem;
        },
        false,
        new ResourceReference(900, Identifier.ofVanilla("models/item/diamond_chestplate"), referenceId)
);
```

## Using ordinals
Not all resource types are susceptible to a broad event. For instance, tags (like `#axes`) can have multiple files
declared for the same identifier. To fix this, events can declare an ordinal value.

Below is the definition of `MixsonEventTypes.BaseEvent`:
```java
interface BaseEvent<T> {
    default int ordinal() {
        return -1;
    }

    String getName();

    T runEvent(AssociatedMixsonEvent event, JsonElement elem, HashMap<ResourceLocation, BuiltResourceReference> references);
}
```
The only method that will be used in this section is `BaseEvent#ordinal`. `BaseEvent#getName` can be used for debugging
which is discussed in a different section while `BaseEvent#runEvent` is used internally and not for the user.

The ordinal value specifies which resource from a list of resources under the same identifier gets the event applied to.
As seen, the default ordinal value is `-1`, which means that the event is run on all resources of the given identifier.

The order in which resources are processes is determined by their priority in the resourcepack / datapack selector menu.
For mods, the order is determined by when the mod is loaded. Ordinals should only be used when attempting to avoid errors
since they are unreliable when more content is added. The first resource (at ordinal `0`) will always be the resource 
provided by Minecraft.

### Ordinal Example
This example uses a modification event to modify only the first instance of `tags/item/axes` by removing the entry for
`minecraft:diamond_axe`:
```java
Mixson.registerModificationEvent(
    ResourceLocation.ofVanilla("tags/item/axes"),
    ResourceLocation.of("modid", "remove_axe"),
    new ModificationEvent() {
        @Override
        public @NotNull JsonElement run(JsonElement elem) {
            JsonObject object = elem.getAsJsonObject();
            JsonArray values = object.getAsJsonArray("values");
            List<JsonElement> asList = values.asList();
            for (int i = 0; i < asList.size(); i++) {
                JsonElement value = asList.get(i);
                if (value.getAsString().equals("minecraft:diamond_axe")) {
                    values.remove(i);
                    return elem;
                }
            }
            return elem;
        }

        @Override
        public int ordinal() {
            return 0;
        }
    }
);
```

## Registering a Creation Event

Creation Events insert resources as if they were loaded like a normal json file. Creation events attach themselves to another resource to know when to run.

The simple variation uses the `CreationEvent` which is defined as below:
```java
public interface CreationEvent extends MixsonEventTypes.Creation {

    @Nullable JsonElement run();

}
```
The interface does not provide anything. Instead, it is expected to return the json file to be inserted as a new resource. The creation events are the only events that are allowed to return the value of `null`. If such a value is returned, the event is canceled and no resource is made.

There is one method for registering a simple creation event:
```java
    void registerCreationEvent(Identifier associatedResourceId, Identifier resourceId, final CreationEvent event, boolean silentlyFail)
```
Creation events do not take in priority values. They will always have a priority value of `1000`, or the default value.

The `associatedResourceId` is the identifier to the resource the event will attach itself to. The event will only run if this resource is found.

The `resourceId` is the name of the newly created resource. This will be used by Minecraft to identify the resource.

### Creation Example

This event will create an item model for `modid:bismuth_axe` when the iron axe is discovered:
```java
Mixson.registerCreationEvent(
        Identifier.ofVanilla("models/item/iron_axe"),
        Identifier.of("modid", "models/item/bismuth_axe"),
        () -> {
            return JsonParser.parseString("""
                    {
                      "parent": "minecraft:item/handheld",
                      "textures": {
                        "layer0": "minecraft:item/bismuth_axe"
                      }
                    }""");
        },
        false
);
```

## Registering an Advanced Creation Event

The `AdvancedCreationEvent` is defined as follows:
```java
public interface AdvancedCreationEvent extends MixsonEventTypes.Creation {

    @Nullable JsonElement run(HashMap<Identifier, BuiltResourceReference> references);

}
```
The method provides a hashmap of references just like `AdvancedModificationEvent`.

Like the simple variation, there is only one method for registering the event:
```java
void registerCreationEvent(Identifier associatedResourceId, Identifier resourceId, final AdvancedCreationEvent event, boolean silentlyFail, final ResourceReference... references)
```
Also like the simple creation register method, there is no priority parameter. Instead, the event will take on the highest priority value of the given references.

### Advanced Creation Example

This event will create an item model for `modid:bismuth_axe` based off of the model 'models/item/iron_axe':
```java
Identifier bismuthReference = Identifier.of("modid:bismuth_reference");

Mixson.registerCreationEvent(
        Identifier.ofVanilla("models/item/iron_axe"),
        Identifier.of("modid", "models/item/bismuth_axe"),
        (references) -> {
            JsonObject axe = references.get(bismuthReference).consume().getAsJsonObject();
            axe.getAsJsonObject("textures").addProperty("layer0", "modid:item/bismuth_axe");
            return axe;
        },
        false,
        new ResourceReference(1000, Identifier.ofVanilla("models/item/iron_axe"), bismuthReference)
);
```
## Registering a Deletion Event

To put it simply, deletion events remove resources discovered by Minecraft before they are read. It is highly suggested that these events be used sparingly since they overwrite an modifications made to the resource or any that would have been applied. If the goal is to overwrite the resource, the preferred method would be using a modification event and not returning the provided JsonElement.

With that said, the `DeletionEvent` interface is defined as follows:
```java
public interface DeletionEvent extends MixsonEventTypes.Deletion {
    
    boolean run();
    
}
```
Just as with the creation events, the method does not provide any parameters. The method is expected to return a boolean as to whether the resource is to be deleted. Returning `true` will remove the resource while `false` will cancel the deletion.

There is only one method provided for registering Deletion Events:
```java
    void registerDeletionEvent(int priority, Identifier resourceId, Identifier eventId, final DeletionEvent event, boolean silentlyFail)
```
The `resourceId` is the resource file that is up for deletion.

### Deletion Event Example

This event will delete the item model for `othermodid:bismuth_axe` unconditionally:
```java
Mixson.registerDeletionEvent(
        Mixson.DEFAULT_PRIORITY,
        Identifier.of("othermodid", "models/item/bismuth_axe"),
        Identifier.of("modid", "testevent"),
        () -> true,
        false
);
```

## Registering an Advanced Deletion Event

Once again, the advanced variation provides a map of references declared with the event.

the interface below is `AdvancedDeletionEvent`:
```java
public interface AdvancedDeletionEvent extends MixsonEventTypes.Deletion {
    
    boolean run(HashMap<Identifier, BuiltResourceReference> references);
    
}
```
The interface follows the same principles as `DeletionEvent`

There is only one method provided for registering Advanced Deletion Events:
```java
    void registerDeletionEvent(int priority, Identifier resourceId, Identifier eventId, final AdvancedDeletionEvent event, boolean silentlyFail, final ResourceReference... references)
```

### Advanced Deletion Event Example

This event will delete the item model for `othermodid:bismuth_axe` if the boolean field `delete` in the resource `modid:should_delete` is set to true:
```java
Mixson.registerDeletionEvent(
        Mixson.DEFAULT_PRIORITY,
        Identifier.of("othermodid", "models/item/bismuth_axe"),
        Identifier.of("modid", "testevent"),
        (references) -> {
            JsonElement referenceFile = references.get(deletionReference).consume();
            if(!(referenceFile instanceof JsonObject object)) return false;
            if(!object.has("delete")) return false;
            return object.get("delete").getAsBoolean();
        },
        false,
        new ResourceReference(900, Identifier.of("modid", "should_delete"), deletionReference)
);
```

## Removing Events

To remove a declared event, use the following method:
```java
    boolean removeEvent(Identifier eventId)
```
The method takes in the event id given to the event when it was declared and returns a boolean.
The returned boolean, if true, means an event was found and removed or could not be found if false.

## Debugging

With all of those events, it can become difficult to make sure everything is running as intended. There are three debug
states for Mixson which are stored as the enum `DebugMode` inside of `Mixson`:
```java
enum DebugMode {
    OFF,
    LOG,
    EXPORT
}
```
To change the state of Mixson, use the following method:
```java
    void setDebugMode(Mixson.DebugMode debugMode)
```
Note that the debug state is applied to all events, not just the events in the mod that Mixson was bundled with. How
Mixson responds to a state is dependent on the ordinal of the state, not just the state itself. This means that setting
the state to the value with than ordinal of 2 will also inherit the behaviors of the first and second ordinals.

### OFF
this is the default state. No information is extra information is displayed.

### LOG
this state sends extra information to the log. There will be two message types, registering and running. Registering
messages are sent when an event is registered. It will output the type of event, `eventId`, `resourceId`, and
`priority`. Running messages are sent when an event finds its associated resource and attempts to run. This message does
*not* indicate anything about the success or output of the event. The message will output the type of event,
`eventId`, and `resourceId`. The type of the event is retrieved through the method `BaseEvent#getName`. Events can be
given special names by overriding this method for easier debugging.

#### LOG Examples
Registering Message
```
(Mixson) Registering Advanced Modification Event 'testmod:testevent' on resource 'minecraft:models/item/netherite_chestplate' with priority 1000
```
Running Message
```'
(Mixson) Running Modification Event 'testmod:testevent.json' on resource 'minecraft:models/item/netherite_chestplate.json'
```

### EXPORT
this state will save a copy of a resource after each event associated with it runs. These copies are saved to the `.mixson` inside of the Minecraft game directory. Inside this directory will be directories. These directories will be named the resource that at least one event was associated with. Inside of these directories will be the individual json files for each event.

#### EXPORT Example
In this example, it will be assumed that there are two events associated with `minecraft:models/item/iron_chestplate`. Their ids will be `modid:testevent` and `secondid:otherevent`. The follow is a visual of the folder path:
```
- .mixson
  \ minecraft~models-item-iron_chestplate
    | modid~testevent.json
    \ secondid~otherevent.json
```

---

## Changelog

### <u> **V:0.1.4** </u>
- Added ordinals to events
- Added tags and blockstates to resource discovery
- Fixed Mixson entrypoint loading incorrectly (quilt)

### V:0.1.3.1 (Fabric HotFix)
- Fixed only half of 0.1.3 being uploaded to the repo

### V:0.1.3
- Removed internal reference events from being exported with the EXPORT debug mode

### V:0.1.2
- Added methods for debugging

### V:0.1.1
- Added creation event canceling with null returns
- Added Beta Feature: debugging system

### V:0.1.0
- Added deletion events
- Fixed misleading error messages for modification events

### V:0.0.6.1 (Fabric HotFix)
- Fixed Advanced Creation events always failing with 2+ references

### V:0.0.6
- Moved event type marker interfaces into single interface `MixsonEventTypes`
- Added creation events
- Renamed Mixson events to modification events
- Fixed events for specific resource types running twice

### V:0.0.5
- Added resource referencing to events
- Added deterministic loading order for events of the same priority
- Moved `Mixson` inner classes to separate files
- Fixed mod icon size (fabric)

### V:0.0.4
- Added method for removing registered events
- Added single file resources to resource discovery

### V:0.0.3
- Optimized event searching
- Updated access modifier for `AssociatedMixsonEvent`
- Added silent failing for events

### V:0.0.2
- Added files in the data folder to resource discovery
- Fixed event holder only being able to hold one event per priority value
- Fixed jank method of deserializing the JSON file

### V:0.0.1 (Cannot be built)
- Added Mixson events
