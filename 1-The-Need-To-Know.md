# This wiki page is for version: V:1.1.0

---
# The Need to Know

This page will provide insight as to how the common components in the Mixson system work. The page will *not*
demonstrate any direct implementations of these due to their implementation varying based off of their use case.

## How Events Are Handled

Unlike Mixins, Mixson events are only run when the given resource the event is targeting is being loaded. Examples of
those times would be on world load, on /reload, and on F3+T. This means that events are not necessarily run in the order
they are defined if they are for different resource locations (Ex. `models/item/crossbow` and 'enchantment/multishot').
Each of these events has a `resourceId` and an `EventName`. The `resourceId` specifies what resource is to be altered
while the `EventName` is used for representing the event outside internal works.

## The Runtime
The wiki pages will use the word "runtime" in many places when talking about resource availability as well as for when
things occur. The `MixsonRuntime` is an internal object declared when a new resource type is loaded. This object makes
sure events can be registered during the processing of other events as well as cleaning up objects, such as
`BuiltResourceReferences`, when processing has completed. Runtimes are separate from one another, so if the resource
type `models/item` and `models/block` start at the same time, events from one runtime will not alter the event queue of
the other.

## The MixsonEvent
All events in Mixson leverage the `MixsonEvent` interface. The interface is defined as follows:
```java
public interface MixsonEvent<T> {
    
    void runEvent(EventContext<T> context);

    default int ordinal() {
        return -1;
    }
}
```
The interface is a `FunctionalInterface`, meaning it can be represented with a lambda expression.

Events registered with the default codec, meaning without specifying otherwise during declaration, will always have the type
`JsonElement`. For more details on codecs. See the page "MixsonCodecs".

### Priority
Each event has a priority value to specify how early in the resource type loading the event should be run. The
default priority is `1000` and is represented as an `int`. Events with a lower priority value will be run before events
with a higher priority value.

## Error Handling
By default, Mixson will deadlock or crash the game in the middle of reloading the resources when an event fails. The
failure message should match the pattern below:
```
Failed to interact with json file '[resourceId]' with event '[eventName]'
```
This message will be followed by the full error stack trace as well as the exception and message that causes the event
failure.

There is a separate failure message for when a resource reference fails:
```
Failed to capture json file '[resourceId]' for reference '[referenceId]'
```
An issue report should be created if this error is discovered.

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

## Using Wildcard Modifiers
The `resourceId` can have a wildcard (`*`) to specify that the event should be run on all resources found in that
directory. For instance, the identifier `models/item/*` or `models/item*` will run the provided event on all resources
found in the `models/item/` directory.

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
void setDebugMode(DebugMode debugMode);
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

#### LOG Output Templates
Registering Message
```
Registering '[eventName]' on resource '[resourceId]' with priority [priority]
```
Running Message
```
Running '[eventName]' on resource '[resourceId]'
```

### EXPORT
This state will save a copy of a resource after each event associated with it runs. These copies are saved to the
`.mixson` inside of the Minecraft game directory. Inside this directory will be directories. These directories will be
named the resource that at least one event was associated with. Inside of these directories will be the individual
files for each event.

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
Event ID                        | Calls | File Operations
----------------------------------------------------------
change axe tag                  | 1     | 2
modify wooden pickaxe           | 1     | 1
modify golden pickaxe           | 1     | 1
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
boolean removeEvent(UUID uuid);
```
The method takes in the `uuid` assigned to the event during registration and returns a `boolean`.
The returned `boolean`, if `true`, means the event was found and removed or could not be found if `false`.

## The Referencing System
The referencing system allows events to capture the values of other resources to assist in their task. An example of
this would be an event that aims to copy the texture from the netherite chestplate to the diamond chestplate model.
Although the event could explicitly change the texture with a string literal, the textures would not match if the
netherite chestplate's model changes. The referencing system will allow a copy of the netherite chestplate model to be
provided.

The referencing system starts through creating an instance of `ResourceReference`. `ResourceReference` takes in three
required parameters and one optional one:
```java
ResourceReference(int priority, String resourceId, String referenceId, int ordinal);
ResourceReference(int priority, String resourceId, String referenceId);
```
The `resourceId` is the identifier for the resource the reference is to copy. The `referenceId` is the identifier that
will be used to retrieve a `BuiltResourceReference` from the `EventContext` during runtime. Note that using the same
instance of `ResourceReference` for multiple events will not cause any issues.

The `BuiltResourceReference` is an instance of a referenced resource that is provided to an event.

The object has a single method of use to the user:
```java
Optional<T> retrieve();
```
Note that the type `T` is a generic type. Events registered with the default codec will always have the type
`JsonElement`. For more details on codecs. See the page "MixsonCodecs".

This method will provide the referenced resource. Note that modifying the reference may lead to undefined behavior. The
`Optional<T>` will only be empty if the reference had not been fulfilled either due to it being pointed to a
nonexistent resource, or the priority of the reference is greater than the event, meaning the reference will get filled
after the event gets processed. The `T` is not discarded since a reference may be used multiple times if a
wildcard modifier is used.