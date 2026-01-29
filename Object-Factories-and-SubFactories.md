# Object Factories and SubFactories

The **ObjectFactory** and **ObjectSubFactory** system in the TemporalEngine is designed to **dynamically create, register, and manage game objects** (like items, blocks, entities) in a modular, reusable, and type-safe way.

It provides:
- Centralized creation logic
- Automatic registration into the appropriate `TemporalRegister`
- Optional integration with related objects (e.g., creating a block automatically creates its corresponding item)
- Layered extensions via **SubFactories** for specialized object types

---

## ObjectFactory Interface

```java
public interface ObjectFactory<R> {
    <T extends R> DeferredHolder<R, T> create(String name, Supplier<T> supplier);

    void register(IEventBus eventBus, Class<?>... containers);

    TemporalRegister<R> getRegistry();
}
```

### Responsibilities
* **`create`**: Generates a deferred object (`DeferredHolder`) for a given name and supplier.
* **`register`**: Binds the factory to an `IEventBus` for deferred registration events.
* **`getRegistry`**: Returns the `TemporalRegister` instance associated with this factory.

This interface ensures a consistent mechanism for object creation and registration.

---

## Example: BlockFactory (predefined ObjectFactory child-class by the framework)

`BlockFactory` extends `AbstractObjectFactory<Block>` to provide **specialized block creation**:

* Can create blocks **with or without associated items**
* Automatically registers corresponding `BlockItem`s in `ItemFactory`
* Supports **custom properties** and **supplier-based creation**

### Methods

```java
// Create block without creating an item
DeferredBlock<Block> createWithoutItem(String name, BlockBehaviour.Properties properties)

// Create block with item
DeferredBlock<Block> create(String name, BlockBehaviour.Properties properties, Item.Properties itemProperties)
```

### Usage

```java
BlockFactory blockFactory = InjectionPool.getFromInstance(BlockFactory.class);

// Create a simple block with default item
DeferredBlock<Block> myBlock = blockFactory.create("my_block", BlockPropertiesFactory.normal(), new Item.Properties());

// Create a block without an item
DeferredBlock<Block> rawBlock = blockFactory.createWithoutItem("raw_block", BlockPropertiesFactory.normal());
```

---

## SubFactories

**SubFactories** provide **specialized creation logic** for certain object types:

* Examples: `BushSubFactory`, `FlowerSubFactory`, `LogSubFactory`, etc.
* Extend standard factories for reusable patterns and consistent property handling

### Example: BushSubFactory

```java
public interface BushSubFactory {
    default DeferredBlock<SweetBerryBushBlock> createBush(String name) {
        ...
    }

    default DeferredBlock<SweetBerryBushBlock> createBush(String name, BlockBehaviour.Properties properties) {
        ...
    }
    
    default DeferredBlock<SweetBerryBushBlock> createBush(String name, BlockBehaviour.Properties properties, Item.Properties itemProperties) {
        ...
    }
}
```

---

## Example of Combined Factory

```java
@Injected
public final class ExampleBlockFactory extends BlockFactory 
        implements FlowerSubFactory,
                   LeavesSubFactory,
                   LogSubFactory,
                   SaplingSubFactory,
                   SlabSubFactory,
                   StairSubFactory,
                   ButtonSubFactory,
                   PressurePlateSubFactory,
                   FenceSubFactory,
                   FenceGateSubFactory,
                   DoorSubFactory,
                   TrapDoorSubFactory,
                   SignSubFactory,
                   HangingSignSubFactory {
}
```

* Combines multiple SubFactories into a **single modular factory**
* Provides unified API for creating a wide variety of blocks
* Ensures all created objects are **automatically registered and linked** to their required subcomponents

---

## Real-World Analogy

Think of Object Factories and SubFactories like a **construction toolkit**:

* `ObjectFactory` = general-purpose builder (creates a building)
* `SubFactory` = specialized craftsmen (e.g., roof specialist, window installer)
* Combined, they ensure **all parts of a complex structure are created correctly** and registered in the world automatically

---

## How to Use in Mod Development

1. **Inject the factory** into your mod:

```java
public static final BlockFactory BLOCK_FACTORY = InjectionPool.getFromInstance(BlockFactory.class);
```

1.1. **Or use a combined factory** to handle multiple block types consistently:

```java
public static final ExampleBlockFactory BLOCK_FACTORY = InjectionPool.getFromInstance(ExampleBlockFactory.class);
```

2. **Factories automatically register their objects** in the `TemporalRegister` and event system.

---

## Benefits

* Centralized and type-safe object creation
* Automatic event-driven registration
* Reusable and composable through SubFactories
* Integrates seamlessly with `InjectionPool` and `DeferredRegister`