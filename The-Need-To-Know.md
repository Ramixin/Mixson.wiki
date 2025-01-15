# This wiki page is for version: V:0.2.0

---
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
