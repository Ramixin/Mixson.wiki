**# This wiki page is for version: V:0.2.0

---**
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