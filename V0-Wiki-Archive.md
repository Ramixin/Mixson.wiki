# This wiki page is for version: V:0.2.0

---
# Mixson
A simple, lightweight library for modded Minecraft that allows for .json resource files to be modified, created, or
deleted at runtime through an event-based system.

## Supported MC Versions

| MC Version    | Quilt Version   | Fabric Version  | NeoForge Version |
|---------------|-----------------|-----------------|------------------|
| 1.21.4        | ✅ `v1.0.0`      | ✅ `v1.0.0`      | ✅ `v1.0.0`       |
| 1.21 - 1.21.3 | ✅ `v1.0.0`      | ✅ `v1.0.0`      | ✅  `v1.0.0`      |
| 1.20 - 1.20.6 | ✅ `v1.0.0`      | ❌  Incompatible | ❌  Incompatible  |
| < 1.20        | ❌  Incompatible | ❌  Incompatible | ❌  Incompatible  |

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

This wiki was written using the Yarn mappings for Fabric. Snippets may need to be translated into different mapping
before they can be directly copied and pasted.

## Finally, The Content

The Need To Know: Essential information on how the system works

Inline Calls: Registering events in methods

Annotation Processing: Registering events with annotations


# The Need to Know

This page will provide insight as to how the common components in the Mixson system work. The page will *not*
demonstrate any direct implementations of these due to their implementation varying based off of their use case.

## How Events Are Handled

Unlike Mixins, Mixson events are only run when the given resource the event is targeting is being loaded. Examples of
those times would be on world load, on /reload, and on F3+T. This means that events are not necessarily run in the order
they are defined if they are for different resource locations (Ex. `models/item/crossbow` and 'enchantment/multishot').
Each of these events has a `resourceId` and an `eventId`. The `resourceId` specifies what resource is to be altered
while the `eventId` is an identifier Mixson will use for managing the events as well as for debugging.


### Priority
Each event has a priority value to specify how early in the resource type loading the event should be run. The
default priority is `1000` and is represented as an `int`. Events with a lower priority value will be run before events
with a higher priority value.

## Error Handling
By default, Mixson will deadlock or crash the game in the middle of reloading the resources when an event fails. The
failure message will match the pattern below:
```
Failed to modify json file 'minecraft:file/path' with event 'modid:eventid'
```
This message will be followed by the full error stack trace as well as the exception and message that causes the event
failure.

However, the error can be sent to the log without the exception if the event was registered with the `failSilently`
parameter set to true. Note that this will only work if the error is in the application of the modification. If the
modification causes MC to fail decoding the file, an error will still be thrown.

## Using Ordinals
Not all resource types are susceptible to a broad event. For instance, tags (like `#axes`) can have multiple files
declared for the same identifier. To fix this, events can declare an ordinal value.

The ordinal value specifies which resource from a list of resources under the same identifier gets the event applied to.
By default, the default ordinal value is `-1`, which means that the event is run on all resources of the givenidentifier.

The order in which resources are processes is determined by their priority in the resourcepack / datapack selector menu.
For mods, this order is determined by when the mod is loaded.

## The Base Event

The entire Mixson system uses interfaces to make handling multiple event types much easier. All of these interfaces
inherit from one primary interface: `BaseEvent`. The definition is as follows:
```java
interface BaseEvent<T> {
    default int ordinal() {
        return -1;
    }

    String getName();

    ...
}
```
This interface has two methods of use to the user: `BaseEvent#ordinal` and `BaseEvent#getName`. The `BaseEvent#ordinal`
behaves exact as discussed in the "Using Ordinals" section. The method `BaseEvent#getName` is another method that
could be used for debugging. For an explanation on how this is utilized, see the "Log" division of the section
"Debugging."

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
This is the default state. No information is extra information is displayed.

### LOG
This state sends extra information to the log. There will be two message types, registering and running. Registering
messages are sent when an event is registered. It will output the type of event, `eventId`, `resourceId`, and
`priority`. Running messages are sent when an event finds its associated resource and attempts to run. This message does
*not* indicate anything about the success or output of the event. The message will output the type of event,
`eventId`, and `resourceId`. The type of the event is retrieved through the method `BaseEvent#getName`. Events can be
given special names by overriding this method for easier debugging.

The template for a log message is as follows:
```
(Mixson) Registering [eventName] Event '[eventId]' on resource '[resourceId]' with priority [priority]
```

#### LOG Examples
Registering Message
```
(Mixson) Registering Advanced Modification Event 'testmod:testevent' on resource 'minecraft:models/item/netherite_chestplate' with priority 1000
```
Running Message
```
(Mixson) Running Modification Event 'testmod:testevent.json' on resource 'minecraft:models/item/netherite_chestplate.json'
```

### EXPORT
This state will save a copy of a resource after each event associated with it runs. These copies are saved to the `.mixson` inside of the Minecraft game directory. Inside this directory will be directories. These directories will be named the resource that at least one event was associated with. Inside of these directories will be the individual json files for each event.

#### EXPORT Example
In this example, it will be assumed that there are two events associated with `minecraft:models/item/iron_chestplate`. Their ids will be `modid:testevent` and `secondid:otherevent`. The follow is a visual of the folder path:
```
- .mixson
  \ minecraft~models-item-iron_chestplate
    | modid~testevent.json
    \ secondid~otherevent.json
```

Another debugging tool is the Mixson command. For Fabric and Quilt users, the respective api must be present to use this
feature. The `/Mixson` is available on both the server and client. When run, it will dump a report that states what
events ran, how many times, and on how many files into the log. The report will resemble as follows:
```java
event id                         | Calls | File Operations
----------------------------------------------------------
modid:change_axe_tag.json        | 1     | 2
modid:modify_wooden_pickaxe.json | 1     | 1
modid:modify_golden_pickaxe.json | 1     | 1
----------------------------------------------------------
```
The `Calls` section refers to how many times the resource the event targets was discovered which lead to a triggering of
the event. The `File Operations` section states how many cumulative files the event changed through each call.

This report does *not* clear on its own since there is no definite way of knowing when that should occur. Instead,
the command `/mixson clear` can be used to clear the report. Without clearing the report, the call counts and operation
counts will continue to add onto one another as reloads occur.

## Removing Events

To remove a declared event, use the following method:
```java
    boolean removeEvent(Identifier eventId)
```
The method takes in the `eventId` given to the event when it was declared and returns a boolean.
The returned boolean, if `true`, means an event was found and removed or could not be found if `false`.

## The Referencing System
The referencing system allows events to capture the values of other resources to assist in their task. An example of
this would be an event that aims to copy the texture from the netherite chestplate to the diamond chestplate model.
Although the event could explicitly change the texture with a string literal, the textures would not match if the
netherite chestplate's model changes. The referencing system will allow a copy of the netherite chestplate model to be
provided.

The `BuiltResourceReference` is an instance of a referenced resource that is provided to an event.
The object is defined as follows:
```java
    JsonElement consume()
```
This method will provide a copy of the referenced resource. Note that modifying the reference *will not* modify the
resource. Also note that the `BuiltResourceReference` discards the reference value once the method is called, and it is
only replenished on the next reload cycle. If the method is called before the reference was provided the resource, the
method will throw a `MixsonError`. An event can also have references to the same file it is attempting to change.

The implementation of defining a reference varies depending on how the event is registered. Generally, a reference has
three fields: `priority`, `resourceId`, `referenceId`.

`priority` acts exact as specified in the section "Priority."
**The priority of a reference MUST be less than the event's. If not, the reference will always fail**.

`resourceId` specifies the resource that is to be referenced.

`referenceId` acts like `eventId` in the sense that it is used internally for handling events as well as for debugging.
However, the `referenceId` may also be required to retrieve the `BuiltResourceEvent` for the event depending on the
implementation.

---

# Inline Events

## Registering a Modification Event

All methods for registering Mixson events are found in the `Mixson` class. Simple events leverage the `ModificationEvent` functional interface which is defined as below:
```java
public interface ModificationEvent extends MixsonEventTypes.Modification {

    @NotNull JsonElement run(JsonElement elem);

}
```
All types of events provided by Mixson extend the `MixsonEventTypes.BaseEvent` interface.

The `run` method will provide the `JsonElement` of the requested Resource. The event is expected to return the
*provided* resource with the modifications made. Note that if the modifications cause the file to be malformed in the
eyes of Minecraft, Mixson will not be able to throw an error since the error can only be discovered once the resource
is fully interpreted.

There are three methods for registering simple events:
```java
    void registerModificationEvent(Identifier resourceId, Identifier eventId, ModificationEvent event)

    void registerModificationEvent(int priority, Identifier resourceId, Identifier eventId, ModificationEvent event)

    void registerModificationEvent(int priority, Identifier resourceId, Identifier eventId, AdvancedModificationEvent event, boolean failSilently)
```

The `event` is an instance of the `ModificationEvent` to apply the desired modifications.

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

## Registering an Advanced Modification Event

Advanced Events leverage the referencing system so that other resources can be a part of the modification of another.

To begin, the `AdvancedModificationEvent` interface is defined as follows:
```java
public interface AdvancedModificationEvent extends MixsonEventTypes.Modification {

    @NotNull JsonElement run(JsonElement elem, HashMap<Identifier, BuiltResourceReference> references);

}
```
The `AdvancedModificationEvent` provides a hashmap with all references the event was defined to carry.

There is only one method for registering advanced modification events:
```java
    void registerModificationEvent(int priority, Identifier resourceId, Identifier eventId, AdvancedModificationEvent event, boolean silentlyFail, ResourceReference... references)
```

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

## Registering a Creation Event

Creation Events insert resources as if they were loaded like a normal json file.

The simple variation uses the `CreationEvent` which is defined as below:
```java
public interface CreationEvent extends MixsonEventTypes.Creation {

    @Nullable JsonElement run();

}
```
The interface does not provide anything. Instead, it is expected to return the json file to be inserted as a new
resource. The creation events are the only events that are allowed to return the value of `null`. If such a value is
returned, the event is canceled and no resource is made.

There is one method for registering a creation event:
```java
    void registerCreationEvent(Identifier associatedResourceId, Identifier resourceId, final CreationEvent event, boolean silentlyFail)
```
Creation events do not take in priority values. They will always have a priority value of `1000`, or the default value.

The `associatedResourceId` is equivalent to the `resourceId` in other events. Since there is no definite time resources
are loaded, creation events target a resource that, if found, will trigger the event.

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
Also like the simple creation register method, there is no priority parameter. Instead, the event will take on the
highest priority value of the given references.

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

To put it simply, deletion events remove resources discovered by Minecraft before they are read. It is highly suggested
that these events be used sparingly since they overwrite any modifications made to the resource or any that would have
been applied.

With that said, the `DeletionEvent` interface is defined as follows:
```java
public interface DeletionEvent extends MixsonEventTypes.Deletion {
    
    boolean run();
    
}
```
Just as with the creation events, the method does not provide any parameters. The method is expected to return a boolean
whether the resource is to be deleted. Returning `true` will remove the resource while `false` will cancel the deletion.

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

This event will delete the item model for `othermodid:bismuth_axe` if the boolean field `delete` in the resource
`modid:should_delete` is set to true:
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

---
# The APT (Annotation Processor)
Mixson provides an annotation processor to allow users to create clean, easy to maintain events.
Classes that utilize the APT are not strictly required to contain only Mixson methods. This means classes, such as an
entrypoint for Fabric/Quilt, could be processed.

## Adding Classes to the Processor
The exact details of implementation vary depending on the mod loader.

### Fabric
For Fabric, the class names will be listed in the metadata json file (`fabric.mod.json`).
Insert the following into the file under the root object:
```json
{
  ...
  "custom": {
    "mixsonAPT": [
      "path.to.the.Class"
    ]
  }
  ...
}
```
The fully qualified names of the classes to be processed will be put into the `mixsonAPT` array similarly to how the
entrypoint classes are defined.

### Quilt
The Quilt location for declaring classes to be processed is in the meta .json file (`quilt.mod.json`).
Insert the following into the file under the root object:
```json
{
  ...
  "mixson": [
    "path.to.the.Class"
  ]
  ...
}
```
The fully qualified names of the classes to be processed will be put into the `mixson` array similarly to how the
entrypoint classes are defined.

### NeoForge

The NeoForge location for declaring classes to be processed is in the `neoforge.mods.toml` file.
Insert the following into the file:
```toml
[[mixson]]
config = [
    "path.to.the.Class"
]
```
The fully qualified names of the classes to be processed will be put into the `config` array of strings under the
"Mixson" header.

## Notes on valid methods for events
Events should only ever be applied to implemented, static methods. This means the method cannot be abstract or
non-static. Mixson will *not* detect if these are violated and not doing so will lead to ambiguous errors when the event
inevitably fails.

## Registering a Modification Event

To register a modification event, annotation a method that takes in a single `JsonElement` parameter and returns a
`JsonElement` with `@ModificationEvent`.

The definition of `@ModificationEvent` is as follows:
```java
public @interface ModificationEvent {

    String[] value();

    String eventId() default "";

    int priority() default Mixson.DEFAULT_PRIORITY;

    boolean failSilently() default false;

    int ordinal() default -1;

    ...
}
```
the `value` is equivalent to `resourceId`. The annotation can take in several resources to be applied to the same event.

the `eventId` is not by default required. If an `eventId` is not provided, the processor will use the method name as the
identifier. The identifier is mapped as follows:
`$ -> :`
`X -> _x`
`_ -> /`.

For example, the method named `modid$model_item_ironBlock` will generate the identifier `modid:model/item/iron_block`.

### Modification Example
The following event will change the texture of the iron block to that of the coal block:
```java
@ModificationEvent("models/block/iron_block")
private static JsonElement modid$changeIronBlockModel(JsonElement element) {
    JsonObject object = element.getAsJsonObject();
    object.getAsJsonObject("textures").addProperty("all", "minecraft:block/coal_block");
    return element;
}
```

## Using References
Unlike inline calls, there is not a separate method for using the reference system. Instead, parameters are added to
the method annotated with `@Reference`.

The definition of `@Reference` is as follows:
```java
public @interface Reference {

    String value();

    int priority() default Mixson.DEFAULT_PRIORITY;

    String referenceId() default "";

}
```
The `value` is equivalent to `resourceId`.

The `referenceId` can be left blank and be autogenerated just as `eventId` can.

### Referencing Example
```java
@ModificationEvent("models/block/iron_block")
private static JsonElement modid$changeIronBlockModel(JsonElement element, @Reference("models/block/coal_block") BuiltResourceReference modid$coalBlockReference) {
    JsonObject object = element.getAsJsonObject();
    String val = modid$coalBlockReference.consume().getAsJsonObject().getAsJsonObject("textures").get("all").getAsString();
    object.getAsJsonObject("textures").addProperty("all", val);
    return element;
}
```

## Registering a Creation Event
To register a creation event, annotation a method with no parameters and returns a
`JsonElement` with `@CreationEvent`.

The `@CreationEvent` annotation is defined as follows:
```java
public @interface CreationEvent {

    String[] value();

    String eventId() default "";

    boolean failSilently() default false;

    int ordinal() default -1;

    ...
}
```

The event is defined similarly to the `@ModificationEvent` besides the absence of a `priority` field.

### Creation Event Example

The follow event creates a block model for the block `modid:bismuth_block`:
```java
@CreationEvent("modid:generator_one")
private static JsonElement modid$models_block_bismuthBlock() {
    JsonObject object = new JsonObject();
    object.addProperty("parent", "minecraft:block/cube_all");
    JsonObject textures = new JsonObject();
    textures.addProperty("all", "modid:block/bismuth_block");
    object.addProperty("textures", textures);
    return object;
}
```

## Registering a Deletion Event

A deletion event can be applied to a method that takes in no parameters and returns a boolean value.

Once again, the `@DeletionEvent` annotation is practically a direct copy of the `@ModificationEvent`:
```java
public @interface DeletionEvent {

    String[] value();

    String eventId() default "";

    int priority() default Mixson.DEFAULT_PRIORITY;

    boolean failSilently() default false;

    int ordinal() default -1;

    ...
}
```

### Deletion Event Example
The follow event will delete the model for the diamond block:
```java
@DeletionEvent(value = "models/block/diamond_block", eventId = "modid:delete_diamond_block")
private static boolean deleteDiamondBlockModel() {
    return true;
}
```

## The Generator
Sometimes, the resources that are going to be modified may not be known until runtime. To allow `resourceId`s and
`eventId`s to be generated at runtime, events leverage the generative system. In this system, events call methods marked
with the `@Generator` annotation to load what resources they are to be assigned to. Note that the generator is only run
once during generation and never again.

The `@Generator` method is to be applied to a method that takes a single parameter of type `GeneratorContext` and return
type `void`.

`GeneratorContext` is defined as follows:
```java
public class GeneratorContext {

    ...

    public void addFile(String resourceId, String eventId) {
        resourceIds.add(resourceId);
        eventIds.add(eventId);
    }

    ...
}
```
The `GeneratorContext#addFile` method is used to add files to the context to be added to the generative event.

The `@Generator` annotation is declared as follows:
```java
public @interface Generator {

    String value();

}
```
the `value` acts as an identifier for the generator to be referenced with by events.

### Generator Example
This generator will add two resources to be modified:
```java
@Generator("modid:generator_id")
private static void generatorOne(GeneratorContext context) {
    context.addFile("models/item/wooden_pickaxe", "modid:modify_wooden_pickaxe");
    context.addFile("models/item/golden_pickaxe", "modid:modify_golden_pickaxe");
}
```

## Using Generative Events
Each registration annotation has an associated generative annotation:
```
@ModificationEvent -> @GenerativeModificationEvent
@CreationEvent -> @GenerativeCreationEvent
@DeletionEvent -> @GenerativeDeletionEvent
```
Instead of taking in `resourceId` and `eventId`, generative events take in a `generatorId` (as `value`).

Below is the definition of the `@GenerativeModificationEvent`:
```java
public @interface GenerativeModificationEvent {

    String value();

    int priority() default Mixson.DEFAULT_PRIORITY;

    boolean failSilently() default false;

    int ordinal() default -1;

    boolean external() default false;

    ...
}
```

the `external` field specifies if the generator may be found outside the class that the method was declared in.

### Generative Modification Example
The following event runs the generator `modid:generator_one` to put the netherite pickaxe texture on different sources:
```java
@GenerativeModificationEvent("modid:generator_one")
private static JsonElement changeWoodenAndGoldenPickaxeTexture(JsonElement element, @Reference("models/item/netherite_pickaxe") BuiltResourceReference modid$netheritePickaxeModel) {
    JsonObject object = element.getAsJsonObject();
    String val = modid$netheritePickaxeModel.consume().getAsJsonObject().getAsJsonObject("textures").get("layer0").getAsString();
    object.getAsJsonObject("textures").addProperty("layer0", val);
    return element;
}

@Generator("modid:generator_one")
private static void generatorOne(GeneratorContext context) {
    context.addFile("models/item/wooden_pickaxe", "modid:modify_wooden_pickaxe");
    context.addFile("models/item/golden_pickaxe", "modid:modify_golden_pickaxe");
}
```
