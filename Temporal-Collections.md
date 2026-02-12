# Temporal Collections

The temporal collections provide specialized data structures with automatic cleanup and temporal behavior for the Temporal API framework. These collections are designed to manage temporary data that should be consumed or cleared after specific operations, making them ideal for event handling and registration scenarios.

## Responsibilities / Purpose

The temporal collections are responsible for:
- **Automatic Data Cleanup**: Removing entries upon access or after specified operation counts
- **Memory Management**: Preventing memory leaks in long-running applications
- **Event Registration**: Managing temporary registration queues and maps
- **Temporal Data Storage**: Providing storage that automatically expires or clears
- **Framework Integration**: Supporting the event-driven architecture of the Temporal API

## How it works

The temporal collections operate through a combination of access-based removal and count-based clearing:

1. **Access-Based Removal**: Maps and BiMaps remove entries when accessed via `get()` or `getOrDefault()`
2. **Count-Based Clearing**: All collections track forEach operations and clear after reaching a specified limit
3. **Delegate Pattern**: Collections delegate to standard Java collections while adding temporal behavior
4. **Automatic Lifecycle**: Collections manage their own cleanup without requiring external intervention

The temporal behavior ensures that data is consumed or expired at the appropriate time, preventing accumulation of stale data.

## How to use / Configure

### TemporalMap

A map that removes entries when accessed and clears after a specified number of forEach operations.

```java
// Default constructor - clears after 1 forEach operation
TemporalMap<String, Integer> map = new TemporalMap<>();

// Custom limit - clears after 5 forEach operations
TemporalMap<String, Integer> map = new TemporalMap((byte) 5);

// Custom count and limit - starts with count 3, clears after 5 operations
TemporalMap<String, Integer> map = new TemporalMap((byte) 3, (byte) 5);

// With custom delegate
Map<String, Integer> customMap = new HashMap<>();
TemporalMap<String, Integer> map = new TemporalMap<>(customMap, (byte) 3);
```

**Key Features:**
- Entries are automatically removed when accessed via `get()` or `getOrDefault()`
- Collection clears after specified number of `forEach()` operations
- Implements standard `Map<K, V>` interface

**Usage Example:**
```java
public static final Map<ModelLayerLocation, LayerDefinition> LAYERS = new TemporalMap<>();

// Adding entries
LAYERS.put(location, definition);

// Access removes the entry
LayerDefinition def = LAYERS.get(location); // Entry removed after access

// Processing with automatic cleanup
LAYERS.forEach((location, definition) -> {
    event.registerLayerDefinition(location, () -> definition);
}); // Clears after reaching limit
```

### TemporalQueue

A queue that clears after a specified number of forEach operations.

```java
// Default constructor - clears after 1 forEach operation
TemporalQueue<Consumer<Event>> queue = new TemporalQueue<>();

// Custom limit - clears after 3 forEach operations
TemporalQueue<Consumer<Event>> queue = new TemporalQueue((byte) 3);

// Custom count and limit
TemporalQueue<Consumer<Event>> queue = new TemporalQueue((byte) 1, (byte) 3);

// With custom delegate
Queue<Consumer<Event>> customQueue = new ArrayDeque<>();
TemporalQueue<Consumer<Event>> queue = new TemporalQueue<>(customQueue, (byte) 3);
```

**Key Features:**
- Standard queue operations (add, remove, poll, offer)
- Collection clears after specified number of `forEach()` operations
- Implements standard `Queue<E>` interface

**Usage Example:**
```java
public static final Queue<Consumer<RegisterRenderersEvent>> RENDERING_REGISTRIES = new TemporalQueue<>();

// Adding registration consumers
RENDERING_REGISTRIES.add(event -> {
    event.registerEntityRenderer(entityType, context -> new CustomRenderer(context));
});

// Processing with automatic cleanup
RENDERING_REGISTRIES.forEach(consumer -> consumer.accept(event));
// Queue clears after reaching limit
```

### TemporalBiMap

A bi-directional map that removes entries when accessed and clears after specified forEach operations.

```java
// Default constructor - clears after 1 forEach operation
TemporalBiMap<String, Integer> biMap = new TemporalBiMap<>();

// Custom limit - clears after 3 forEach operations
TemporalBiMap<String, Integer> biMap = new TemporalBiMap((byte) 3);

// Custom count and limit
TemporalBiMap<String, Integer> biMap = new TemporalBiMap((byte) 1, (byte) 3);

// With custom delegate
BiMap<String, Integer> customBiMap = HashBiMap.create();
TemporalBiMap<String, Integer> biMap = new TemporalBiMap<>(customBiMap, (byte) 3);
```

**Key Features:**
- Bi-directional mapping with `inverse()` support
- Entries are automatically removed when accessed via `get()` or `getOrDefault()`
- Collection clears after specified number of `forEach()` operations
- Implements Guava's `BiMap<K, V>` interface

**Usage Example:**
```java
TemporalBiMap<String, Integer> biMap = new TemporalBiMap<>();

// Adding bi-directional mappings
biMap.put("key1", 1);
biMap.put("key2", 2);

// Access removes the entry
Integer value = biMap.get("key1"); // Entry removed after access
String reverseKey = biMap.inverse().get(2); // Also removes entry

// Processing with automatic cleanup
biMap.forEach((key, value) -> {
    processMapping(key, value);
}); // Clears after reaching limit
```

## Constructor Parameters

All temporal collections support the following constructor patterns:

- **Default**: Uses default limit of 1 forEach operation
- **Limit Only**: `TemporalCollection(byte limit)` - starts with count 0
- **Count and Limit**: `TemporalCollection(byte count, byte limit)` - custom starting count
- **Delegate Only**: `TemporalCollection(delegate)` - uses default limit with custom delegate
- **Delegate and Limit**: `TemporalCollection(delegate, byte limit)` - custom delegate and limit
- **Delegate, Count, Limit**: `TemporalCollection(delegate, byte count, byte limit)` - full customization

## Extension / Customization Points

The temporal collections can be extended by:

1. **Custom Delegates**: Use any compatible collection implementation as delegate
2. **Custom Limits**: Adjust the forEach operation limit based on use case
3. **Inheritance**: Extend the temporal collections for specialized behavior
4. **Custom Counters**: Modify the counting behavior for different cleanup triggers

## When to use

Use temporal collections when:
- Managing event registration queues that should be consumed after processing
- Storing temporary mappings that should be removed upon access
- Preventing memory leaks in long-running event-driven applications
- Implementing cache-like behavior with automatic expiration
- Managing framework-level temporary data that needs lifecycle management

Do not use these collections when:
- Data persistence is required across multiple operations
- You need standard collection behavior without automatic cleanup
- Long-term storage of data is required
- Access patterns require frequent re-access of the same entries

## Framework Usage

The Temporal API uses these collections extensively:

- **Event Handlers**: `TemporalQueue` for registration consumers
- **Layer Definitions**: `TemporalMap` for model layer locations and definitions
- **Registration Systems**: Temporary storage for pending registrations
- **Metadata Processing**: Automatic cleanup of processed metadata

## Best Practices

- Choose appropriate limits based on expected usage patterns
- Use default limits for single-use scenarios
- Consider memory implications when setting high limits
- Test cleanup behavior in integration scenarios
- Document the temporal nature of collections in API documentation