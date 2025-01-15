# This wiki page is for version: V:0.2.0

---
# Mixson
A simple, lightweight library for modded Minecraft that allows for .json resource files to be modified, created, or
deleted at runtime through an event-based system.

## Supported MC Versions

| MC Version      | Quilt Version    | Fabric Version    | NeoForge Version     |
|-----------------|------------------|-------------------|----------------------|
| 1.21.4          | ✅ `v0.2.0-quilt` | ✅ `v0.2.0-fabric` | ✅ `v0.1.5-neoforge`  |
| 1.21.1 - 1.21.3 | ✅ `v0.2.0-quilt` | ✅ `v0.2.0-fabric` | ✅  `v0.1.5-neoforge` |
| 1.21            | ✅ `v0.2.0-quilt` | ✅ `v0.2.0-fabric` | ❌  Incompatible      |
| 1.20 - 1.20.6   | ✅ `v0.2.0-quilt` | ❌  Incompatible   | ❌  Incompatible      |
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

This wiki was written using the Yarn mappings for Fabric. Snippets may need to be translated into different mapping
before they can be directly copied and pasted.

## Finally, The Content

[The Need To Know](https://github.com/Ramixin/Mixson-Fabric/wiki/1-%E2%80%90-The-Need-To-Know): Essential information on how the system works

[Inline Calls](https://github.com/Ramixin/Mixson-Fabric/wiki/2-%E2%80%90-Inline-Calls): Registering events in methods

[Annotation Processing](https://github.com/Ramixin/Mixson-Fabric/wiki/3-%E2%80%90-Annotation-Processing): Registering events with annotations

---
## Changelog

### <u>**V:0.2.0**</u>
- Added annotation processing

### V:0.1.5
- Added `/mixson` debug command
- Added methods for asserting events ran

### V:0.1.4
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
