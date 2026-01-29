# Event Layer

## Overview

The **Event Layer** is responsible for **activating event handling logic** defined by the mod.

While previous layers:
- prepare objects (Initialization),
- register content (Registry),
- interpret metadata (Metadata),
- expose configuration (Config),

the **Event Layer** answers:

> **“What runtime behavior should react to events?”**

This layer is where **event subscriptions actually become live**.

---

## Core Responsibility

The Event Layer:

- Collects all registered `EventHandler` instances
- Executes their `handle()` method
- Allows handlers to subscribe to NeoForge and mod event buses
- Finalizes event wiring before gameplay begins

It does **not**:
- Fire events
- Implement event logic itself
- Manage event lifecycles

Its role is **activation**, not definition.

---

## EventLayer

### Definition

```java
public class EventLayer implements EngineLayer
processAllTasks()
@Override
public void processAllTasks()
Behavior
HandlerPool handlerPool = SimpleHandlerPool.getInstance();
handlerPool.forEach(eventHandler -> eventHandler.handle());
```

### Step-by-step:
* Obtain the global HandlerPool
* Iterate over all registered EventHandler instances
* Call handle() on each handler
* EventHandlers are passive until this layer runs.

## EventLayerBuilder
### Purpose
```java
public class EventLayerBuilder
```

The builder:
* Adds the EventLayer to the engine
* Immediately processes it when `.and()` is called

```java
this.engineBuilder.processLayer(eventLayer);
```
This guarantees that all event handlers are activated during engine startup.

## EventHandler
### Definition
```java
public interface EventHandler
```

### Role
An EventHandler is a self-contained event wiring unit.

Its responsibility is to:
* Subscribe to events
* Define reactions
* Decide priorities
* All logic is executed inside `handle()`.

## Adapter-based subscriptions
```java
subscribeEvent(Class<T> event, EventAdapter<T, ?> adapter)
```

This allows:
* Separation of event and logic mapping
* Reusable adapters
* Cleaner handlers

## Obtaining Mod EventBus instance
```java
InjectionPool.getFromInstance(IEventBus.class)
```

## HandlerPool Dependency
The Event Layer depends on:
```java
SimpleHandlerPool.getInstance()
```

This implies:
* Handlers are discovered and registered earlier
* Likely during Initialization or Metadata processing
* Event Layer only executes, never discovers

## Mental Model
The Event Layer is the main director and controller of Events logic.

## Summary
The Event Layer:
* Activates all registered EventHandler instances
* Executes event wiring logic
* Connects Temporal API to NeoForge’s event system
* Marks the transition from setup to runtime behavior