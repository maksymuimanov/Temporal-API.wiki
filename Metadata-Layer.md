# Metadata Layer

## Overview

The **Metadata Layer** is the phase where **annotations are interpreted and transformed into executable behavior**.

If previous layers answer:

* *Initialization Layer* - what exists
* *Registry Layer* - what is registered

then the **Metadata Layer** answers:

> **“What does this metadata mean, and what should the engine do with it?”**

This layer is entirely about **annotation handling**.

---

## Core Responsibility

The Metadata Layer is responsible for:
* Scanning all mod classes for annotations
* Routing annotations to **strategies**
* Subscribing strategies to **processors**
* Executing processors in a controlled order

No game objects are created here.
No registries are touched.
Only **metadata interpretation** happens.

---

## High-Level Execution Flow

```text
Classes
  ↓
AnnotationDirectors
  ↓
ProcessorPool
  ↓
AnnotationStrategies
```

This design cleanly separates:
* *Discovery*
* *Decision*
* *Execution*

---

## MetadataLayer

### Definition
```java
public class MetadataLayer implements EngineLayer
```

### Default Strategy Consumers
```java
public static final AnnotationStrategyConsumer SIMPLE_STRATEGY_CONSUMER
public static final AnnotationStrategyConsumer ASYNC_STRATEGY_CONSUMER
```

These are **predefined execution models** for strategies.
> Interpretation:
> They define *how* a strategy is applied (synchronous vs asynchronous),
> not *what* the strategy does.

---

### processAllTasks()
```java
@Override
public void processAllTasks()
```

#### Step-by-step behavior

1. Retrieve all mod classes
```java
Set<Class<?>> classes = ModContext.NEO_MOD.getClasses();
```

2. Execute **default annotation directors**
```java
annotationDirectors.forEach(director -> director.directAll(classes));
```

3. Execute **dynamically injected annotation directors**

```java
InjectionPool.getInstance().getAll(AnnotationDirector.class)
```

4. Execute all registered processors
```java
ProcessorPool processorPool = SimpleProcessorPool.getInstance();
processorPool.processAll();
```

---

### Why two director passes?
* **Default directors** → framework-provided behavior
* **Dynamic directors** → user extensions, plugins, integrations

This allows **third-party metadata processing** without modifying core layers.

---

## MetadataLayerBuilder

### Default configuration

```java
private static final List<AnnotationDirector> DEFAULT_ANNOTATION_DIRECTORS =
    List.of(
        new ClassAnnotationDirector(),
        new FieldAnnotationDirector(),
        new MethodAnnotationDirector()
    );
```

This means:
* Class-level annotations are handled
* Field-level annotations are handled
* Method-level annotations are handled

No annotation is implicitly ignored.

---

### Builder execution
```java
this.engineBuilder.processLayer(this.metadataLayer);
```

The Metadata Layer executes **immediately** when added, ensuring:
* All metadata is resolved
* All processors are prepared
* No runtime surprises later

---

## AnnotationDirector

### Role

An `AnnotationDirector`:
* Scans classes
* Detects annotations
* Selects appropriate strategies
* Subscribes them to processors

It does **not execute logic** itself.
> Interpretation:
> A director is a *router*, not a worker.

---

## Strategy System

### SimpleStrategyPool

```java
public class SimpleStrategyPool implements StrategyPool
```
This is the **global registry of annotation strategies**.

It maps:
* Annotation type
* Target type (class / field / method)
* Strategy scope

---

### Strategy lookup
```java
get(annotationClass, typeClass)
```

This enforces:
* Annotation type must match
* Target type must match

If not found → exception
There is no silent fallback.

---

### Strategy scopes
Strategies are grouped by `StrategyScope`.

Scopes control:
* Which processors receive which strategies
* Execution grouping
* Ordering boundaries

---

## Processor System
### SimpleProcessorPool
```java
public class SimpleProcessorPool implements ProcessorPool
```

This is where **strategies become executable work**.

---

### ProcessorScope
Each processor is identified by:
```java
ProcessorScope
```

This allows:
* Multiple independent processors
* Clear separation of concerns
* Explicit override behavior

---

### Subscribing strategies
```java
processor.subscribe(strategySpec);
```

A strategy is:
* Bound to a processor
* Queued for execution
* Isolated from other scopes

---

### Execution

```java
processAll()
```

This:

* Iterates processors in insertion order
* Calls `process()` on each processor
* Executes subscribed strategies

No processor is skipped.
No implicit ordering.

---

## Overrides & Extensibility

### Strategy overrides
```java
override(scope, from, to)
```

Allows:
* Replacing framework strategies
* Custom behavior without forks
* Safe, scoped modification

---

### Processor overrides

```java
override(scope, processor)
```

Allows:
* Replacing execution logic
* Changing processing model
* Integrating external systems

---

## What This Layer Is NOT

The Metadata Layer does **not**:
* Register blocks, items, or entities
* Touch registries or event buses
* Instantiate gameplay objects
* Execute game logic

It only **interprets annotations and prepares execution**.

---

## Mental Model (Real World)

Think of the Metadata Layer as a **compiler front-end**:
* Annotations as syntax
* Strategies as semantic rules
* Processors as an execution plan

Actual execution happens later, but **decisions are locked here**.

---

## Summary

The Metadata Layer:

* Handles **all annotation processing**
* Converts metadata into executable strategies
* Separates discovery, decision, and execution
* Supports safe overrides and extensions
* Guarantees deterministic processing

It is the **semantic core** of Temporal API.
