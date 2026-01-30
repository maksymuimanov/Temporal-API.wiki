# Chest Loot Modifier Data Generation

The `@GenerateChestLootModifier` annotation enables automated chest loot modifier generation during the `gradle runData` phase. This annotation eliminates the need for manual global loot modifier creation by allowing developers to define chest loot modifications through classes that implement the `ChestModifierDescription` interface.

## Responsibilities / Purpose

The `@GenerateChestLootModifier` annotation serves to:
- **Automate loot modifier generation** - Create global loot modifier files from Java class definitions
- **Modify chest contents** - Add items to specific chest loot tables with configurable chances
- **Type-safe modifier creation** - Provide compile-time validation for modifier properties
- **Integrate with loot system** - Work seamlessly with NeoForge's global loot modifier system
- **Simplify loot customization** - Replace manual data provider implementations

## How it works

The annotation system operates during data generation by scanning classes annotated with `@GenerateChestLootModifier`. Each annotated class must implement `ChestModifierDescription` and provide modifier configuration through method implementations. The framework then generates corresponding global loot modifier JSON files and registers them with the appropriate conditions.

### Core Architecture

- **Type-level annotation** - Applied to classes implementing `ChestModifierDescription`
- **Interface-based configuration** - Modifier properties defined through method implementations
- **Automatic registration** - Classes are automatically discovered and processed during data generation
- **Condition-based application** - Modifiers apply based on chest ID and random chance

## How to use / Configure

### Basic Chest Loot Modifier

```java
@GenerateChestLootModifier
public class ExampleChestModifier implements ChestModifierDescription {
    @Override
    public String getModifierName() {
        return "example_chest_modifier";
    }

    @Override
    public Item getItem() {
        return ExampleItems.EXAMPLE_ITEM;
    }

    @Override
    public String getChestId() {
        return "minecraft:chests/simple_dungeon";
    }

    @Override
    public float getChance() {
        return 0.1F; // 10% chance
    }
}
```

## When to use

- **Chest loot customization** - Use to add mod items to existing chest loot tables
- **Structure-specific loot** - Use when adding items to specific structure chests
- **Balanced loot distribution** - Use for controlled probability-based item addition
- **Cross-mod compatibility** - Use when adding items to other mods' chest types
- **Loot table extension** - Use when modifying vanilla loot without overriding tables

The `@GenerateChestLootModifier` annotation is designed for simple item additions to existing chest loot tables, providing type safety and integration with the framework's ecosystem. For complex loot modifications or multi-item additions, custom loot tables or manual global loot modifier providers offer more flexibility.