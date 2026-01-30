# GenerateDamageType

The `@GenerateDamageType` annotation enables automated damage type data generation during the `gradle runData` phase. This annotation eliminates the need for manual damage type registration by allowing developers to configure damage type properties directly on `ResourceKey<DamageType>` fields.

## Responsibilities / Purpose

The `@GenerateDamageType` annotation serves to:
- **Automate damage type registration** - Create damage type entries from annotated fields
- **Configure damage properties** - Set scaling, exhaustion, effects, and message types
- **Integrate with localization** - Work seamlessly with the framework's translation system
- **Simplify damage type creation** - Replace manual data provider implementations
- **Ensure consistency** - Generate standardized damage type configurations

## How it works

The annotation system operates during data generation by scanning fields annotated with `@GenerateDamageType`. Each annotated field must be a `ResourceKey<DamageType>`, and the annotation properties define the damage type's behavior. The framework registers the damage type with the specified configuration and automatically generates appropriate localization keys.

### Core Architecture

- **Field-level annotation** - Applied to `ResourceKey<DamageType>` fields
- **Property-based configuration** - Damage type behavior defined through annotation properties
- **Automatic registration** - Fields are automatically discovered and processed during data generation
- **Localization integration** - Translation keys generated based on damage type ID

## How to use / Configure

### Basic Damage Type

```java
public final class ModDamageTypes {
    @GenerateDamageType
    public static final ResourceKey<DamageType> EXAMPLE_DAMAGE = 
        ResourceUtils.createKey(Registries.DAMAGE_TYPE, "example");
}
```

### Custom Damage Type Configuration

```java
public final class ModDamageTypes {
    @GenerateDamageType(
        scaling = DamageScaling.WHEN_CAUSED_BY_LIVING_NON_PLAYER,
        exhaustion = 0.2F,
        effects = DamageEffects.HURT,
        message = DeathMessageType.DEFAULT
    )
    public static final ResourceKey<DamageType> CUSTOM_DAMAGE = 
        ResourceUtils.createKey(Registries.DAMAGE_TYPE, "custom");
}
```

### Environmental Damage Type

```java
public final class ModDamageTypes {
    @GenerateDamageType(
        scaling = DamageScaling.NEVER,
        exhaustion = 0.0F,
        effects = DamageEffects.HURT,
        message = DeathMessageType.DEFAULT
    )
    public static final ResourceKey<DamageType> POISON_DAMAGE = 
        ResourceUtils.createKey(Registries.DAMAGE_TYPE, "poison");
}
```

### Player-Only Damage Type

```java
public final class ModDamageTypes {
    @GenerateDamageType(
        scaling = DamageScaling.ALWAYS,
        exhaustion = 0.1F,
        effects = DamageEffects.HURT,
        message = DeathMessageType.PLAYER
    )
    public static final ResourceKey<DamageType> CURSE_DAMAGE = 
        ResourceUtils.createKey(Registries.DAMAGE_TYPE, "curse");
}
```

### High Exhaustion Damage Type

```java
public final class ModDamageTypes {
    @GenerateDamageType(
        scaling = DamageScaling.WHEN_CAUSED_BY_LIVING_NON_PLAYER,
        exhaustion = 0.5F,
        effects = DamageEffects.HURT,
        message = DeathMessageType.DEFAULT
    )
    public static final ResourceKey<DamageType> EXHAUSTING_DAMAGE = 
        ResourceUtils.createKey(Registries.DAMAGE_TYPE, "exhausting");
}
```

### Special Effects Damage Type

```java
public final class ModDamageTypes {
    @GenerateDamageType(
        scaling = DamageScaling.WHEN_CAUSED_BY_LIVING_NON_PLAYER,
        exhaustion = 0.1F,
        effects = DamageEffects.DAMAGE,
        message = DeathMessageType.DEFAULT
    )
    public static final ResourceKey<DamageType> MAGICAL_DAMAGE = 
        ResourceUtils.createKey(Registries.DAMAGE_TYPE, "magical");
}
```

### Damage Type with Localization

```java
public final class ModDamageTypes {
    @TranslateMultiple(americanEnglish = {
        @TranslateAmericanEnglish("Example Damage"),
        @TranslateAmericanEnglish(value = "Killed by {2this}", prefix = "death.attack")
    })
    @GenerateDamageType(
        scaling = DamageScaling.WHEN_CAUSED_BY_LIVING_NON_PLAYER,
        exhaustion = 0.1F,
        effects = DamageEffects.HURT,
        message = DeathMessageType.DEFAULT
    )
    public static final ResourceKey<DamageType> LOCALIZED_DAMAGE = ResourceUtils.createKey(Registries.DAMAGE_TYPE, "localized");
}
```

## Extension and Customization

### Damage Scaling Options

Configure how damage scales with difficulty:

```java
@GenerateDamageType(scaling = DamageScaling.ALWAYS)
// Damage always scales with difficulty

@GenerateDamageType(scaling = DamageScaling.NEVER)
// Damage never scales with difficulty

@GenerateDamageType(scaling = DamageScaling.WHEN_CAUSED_BY_LIVING_NON_PLAYER)
// Damage scales only when caused by living non-player entities (default)
```

### Exhaustion Configuration

Set hunger exhaustion values:

```java
@GenerateDamageType(exhaustion = 0.0F)
// No hunger exhaustion (e.g., poison)

@GenerateDamageType(exhaustion = 0.1F)
// Low exhaustion (default)

@GenerateDamageType(exhaustion = 0.5F)
// High exhaustion (e.g., heavy attacks)

@GenerateDamageType(exhaustion = 1.0F)
// Very high exhaustion (e.g., environmental hazards)
```

### Damage Effects

Specify damage visual/audio effects:

```java
@GenerateDamageType(effects = DamageEffects.HURT)
// Standard hurt effects (default)

@GenerateDamageType(effects = DamageEffects.DAMAGE)
// Damage effects (more intense)

@GenerateDamageType(effects = DamageEffects.THORNS)
// Thorns-like effects
```

### Death Message Types

Configure death message behavior:

```java
@GenerateDamageType(message = DeathMessageType.DEFAULT)
// Standard death message (default)

@GenerateDamageType(message = DeathMessageType.PLAYER)
// Player-specific death message

@GenerateDamageType(message = DeathMessageType.VARIABLE)
// Variable death message with context
```

### Multiple Damage Types

Organize related damage types:

```java
public final class ModDamageTypes {
    @GenerateDamageType
    public static final ResourceKey<DamageType> FIRE_DAMAGE = ResourceUtils.createKey(Registries.DAMAGE_TYPE, "fire");
    
    @GenerateDamageType(exhaustion = 0.0F)
    public static final ResourceKey<DamageType> POISON_DAMAGE = ResourceUtils.createKey(Registries.DAMAGE_TYPE, "poison");
    
    @GenerateDamageType(effects = DamageEffects.DAMAGE)
    public static final ResourceKey<DamageType> MAGIC_DAMAGE = ResourceUtils.createKey(Registries.DAMAGE_TYPE, "magic");
}
```

## When to use

### When to use

- **Custom damage sources** - Use for mod-specific damage types (poison, magic, environmental)
- **Standardized damage** - Use when following Minecraft's damage type conventions
- **Localization integration** - Use when working with the framework's translation system
- **Multiple damage types** - Use for organizing various damage sources in one class
- **Consistent configuration** - Use for uniform damage type setup across the mod

The `@GenerateDamageType` annotation is designed for most custom damage type scenarios, providing type safety and integration with the framework's ecosystem. For highly specialized damage requirements, manual registration offers more direct control over the damage type creation process.