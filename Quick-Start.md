# Quick Start

This section shows a **minimal and correct integration of Temporal API** in a Minecraft mod (NeoForge).
After completing it, you will have:
- a working Temporal Engine initialization
- automatic object registration
- an example of using Temporal API annotations

---

## Minimal Mod with Temporal API

Temporal API is integrated **in the mod constructor** and uses the NeoForge Event Bus.

### Example mod class

```java
@Mod(ExampleMod.MOD_ID)
public class ExampleMod {

    public static final String MOD_ID = "example";

    public ExampleMod(IEventBus modEventBus, ModContainer modContainer) {
        TemporalEngine.run(ExampleMod.class, modEventBus, modContainer);
    }
}
```

### What is happening here?

* `TemporalEngine.run(...)`:
  * scans the mod class
  * initializes the Temporal API system
  * registers components, annotations, and processes
  * attaches itself to the Event Bus

**This is the only place where the Temporal API must be started manually.**

---

## Object Registration (Items)

Temporal API allows you to register objects **declaratively**, using predefined object factories for automated registration and annotations.

### Example items class

```java
public final class ExampleItems {
    private static final ItemFactory ITEM_FACTORY = InjectionPool.getFromInstance(ItemFactory.class);

    @AddCreativeModeTab(CreativeModeTabType.INGREDIENTS)
    @GenerateBasicItemModel
    @TranslateAmericanEnglish("Example Item")
    public static final DeferredItem<?> EXAMPLE_ITEM = ITEM_FACTORY.create("example_item");
}
```

## What does Temporal API do in this example?

### InjectionPool

```java
InjectionPool.getFromInstance(ItemFactory.class);
```

* retrieves a ready-to-use `ItemFactory` instance
* managed by the Temporal Engine
* no manual creation or registration required

---

### Annotations

Temporal API analyzes the `EXAMPLE_ITEM` field and, based on the annotations (use `runData` for datagen):

#### `@AddCreativeModeTab`

* adds the item to the specified Creative Mode tab

#### `@GenerateBasicItemModel`

* generates a basic item model JSON

#### `@TranslateAmericanEnglish`

* creates an entry in `en_us.json` without manually writing language files

All of this happens **without any additional registration code**.

---

## Example Mod
Also, check out other examples in [Example Mod](https://github.com/maksymuimanov/Temporal-API/tree/master/neoforged-example)