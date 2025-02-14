# This wiki page is for version: V:1.1.0

# The Event Context
The entire event system in Mixson revolves around using the `EventContext`. Each subsection of the wiki page will detail
a method and its purpose.

Note that the `EventContext` uses a generic type `T`. This type will default to `JsonElement` unless specified otherwise
during event declaration. For more detail, see the page "MixsonCodecs".

## getFile
```java
T getFile();
```
**Returns**: a reference of the resource the event is targeting. Modifying this will modify the resource.

## getResourceId
```java
Identifier getResourceId();
```
**Returns**: an `Identifier` for the resource the event is acting upon. This may be different from the `resourceId`
specified when the event is declared due to wildcard modifiers.

## getEventName
```java
String getEventName();
```
**Returns**: a `String` of the `eventName` given to the event during registration.

## getEvent
```java
BuiltMixsonEvent<T> getEvent();
```
**Returns**: a `BuiltMixsonEvent` for the given event. This object is used internally but can be used to retrieve
additional information such as the event `uuid`.

## getPriority
```java
int getPriority();
```
**Returns**: a `int` from the `priority` of the given event.

## getReference
```java
BuiltResourceReference<T> getReference(String id);
```
**Parameter "id"**: the `id` is to be the same variable used when declaring a `ResourceReference` in the `referenceId`
field.

**Returns**: a `BuiltResourceReference` generated for the given event.

## markForDeletion
```java
void markForDeletion(boolean shouldDelete);
```
**Parameter "shouldDelete"**: the `shouldDelete` is to be a boolean value stating if the resource being acted upon
should be deleted at the end of runtime. Proceeding calls to `EventContext#markForDeletion` override the previous calls.

## createResource(ResourceLocation, T)
```java
void createResource(Identifier id, T elem);
```
**Parameter "id"**: the `id` is to be an `Identifier` for the new resource.

**Parameter "elem"**: the `elem` is to be of type `T` of the resource to be created.

**Throws**: throws `IllegalCallerException` if used when processing an indexed resource.

## createResource(T)
```java
void createResource(T elem);
```
**Parameter "elem"**: the `elem` is to be of type `T` of the resource to be created.

**Throws**: throws `IllegalCallerException` if used when processing an identified resource.

## cancelFutureEvent
```java
void cancelFutureEvent(UUID uuid);
```
**Parameter "uuid"**: the `uuid` of the event to be canceled for the given runtime.

## registerRuntimeEvent
```java
void registerRuntimeEvent(int priority, String resourceId, String eventName, MixsonEvent<T> event, boolean failSilently, ResourceReference... references);
```
**Parameters**: takes in all normal values for event registration.

Runtime events are not saved with the other events and are discarded at the end of runtime.

## registerDualEvent
```java
void registerDualEvent(int priority, String resourceId, String eventName, MixsonEvent<T> event, boolean failSilently, ResourceReference... references);
```
**Parameters**: takes in all normal values for event registration.

Dual events are both saved with the other events and are added to the runtime.

## getCreationType
```java
ContextCreationType getCreationType();
```
**Returns**: the `ContextCreationType` for the given context.

### ContextCreationType
`ContextCreationType` is defined as follows:
```java
public enum ContextCreationType {
    IDENTIFIED,
    INDEXED
}
```
The type is used to determine which `EventContext#createResource` is to be used.
