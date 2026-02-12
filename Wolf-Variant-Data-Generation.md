# Wolf Variant Data Generation

The `GenerateWolfVariant` annotation automates the registration of wolf variants with biome-specific spawning behavior. It eliminates the need for manual JSON asset creation by programmatically registering wolf variants and their associated biome tags during data generation.

## Responsibilities / Purpose

- **Automates variant registration**: Generates wolf variant definitions without manual JSON files
- **Biome integration**: Links wolf variants to specific biome tags for natural spawning
- **Texture management**: Automatically handles wild, tamed, and angry texture variants
- **Tag preparation**: Integrates with the biome tag system for dynamic tag resolution

## How it works

1. **Annotation processing**: The framework scans fields annotated with `@GenerateWolfVariant`
2. **Data extraction**: Extracts the wolf variant `ResourceKey` and annotation parameters
3. **Tag container registration**: Registers the specified biome tag container class for tag resolution
4. **Description creation**: Creates a `WolfVariantDescription` record with variant and biome tag
5. **Queue storage**: Stores the description in `ApiWolfVariantProvider.VARIANTS` queue
6. **Bootstrap registration**: During data generation, the `ApiWolfVariantProvider` processes variants:
   - Resolves biome tags through `BiomeTagDynamicPreparer`
   - Constructs texture paths for wild, tamed, and angry states
   - Registers the wolf variant with the bootstrap context

## How to use / Configure

Apply the annotation to `ResourceKey<WolfVariant>` fields:

```java
public final class ExampleWolfVariants {
    @TranslateAmericanEnglish("Example Wolf Variant")
    @GenerateWolfVariant(biomeTag = "minecraft:is_nether")
    public static final ResourceKey<WolfVariant> EXAMPLE_WOLF_VARIANT = 
        ResourceUtils.createKey(Registries.WOLF_VARIANT, "example");
}
```

### Annotation Parameters

- **`biomeTag`** (required): Resource location of the biome tag (e.g., `"minecraft:is_nether"`)
  - Must be a valid biome tag registered in the tag system
  - Determines where the wolf variant can naturally spawn
- **`biomeTagContainer`** (optional, default: `Object.class`): Class containing biome tag constants
  - Used for tag resolution and validation
  - Predefined values: `BiomeTags.class`, `Tags.Biomes.class`
  - Default uses the standard tag containers

### Asset Requirements

Place wolf texture files in the appropriate resource directory:
```
src/main/resources/assets/modid/textures/entity/wolf/
├── example.png          # Wild texture
├── example_tame.png     # Tamed texture
└── example_angry.png    # Angry texture
```

### Supported Biome Tags

By default, you can use biome tags included from `BiomeTags` and `Tags.Biomes`

## When to use

- **Custom wolf variants**: When creating wolves with unique appearances
- **Biome-specific spawning**: When wolves should only appear in certain biomes
- **Texture variants**: When you need different textures for wild, tamed, and angry states
- **Data-driven mods**: When you want to avoid manual JSON asset management

## Extension Points

The annotation integrates with the Temporal API's metadata processing system:

- **Strategy implementation**: `GenerateWolfVariantStrategy` handles the processing logic
- **Data provider**: `ApiWolfVariantProvider` implements `WolfVariantProvider`
- **Tag preparation**: `BiomeTagDynamicPreparer` manages biome tag resolution
- **Custom providers**: Can implement `WolfVariantProvider` for additional variant generation needs

The annotation works in conjunction with translation annotations like `@TranslateAmericanEnglish` to provide complete wolf variant registration and localization capabilities.