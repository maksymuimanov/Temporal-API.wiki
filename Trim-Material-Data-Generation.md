# Trim Material Data Generation

The `@GenerateTrimMaterial` annotation is a data generation annotation that automatically creates armor trim material definitions for Minecraft mods using the Temporal API. It eliminates the need for manual JSON configuration by generating the necessary data providers at runtime.

## Responsibilities / Purpose

- **Automatic data generation**: Creates trim material definitions without manual JSON files
- **Metadata association**: Links trim materials to their ingredient items, colors, and model properties
- **Integration with data providers**: Seamlessly integrates with NeoForge's trim material data generation system
- **Type safety**: Ensures compile-time validation of trim material configurations

## How it works

1. **Annotation processing**: The annotation is processed by `GenerateTrimMaterialStrategy` during the data generation phase
2. **Field extraction**: The strategy extracts the `ResourceKey<TrimMaterial>` from the annotated field
3. **Description creation**: Creates a `TrimMaterialDescription` containing all trim material metadata
4. **Provider registration**: Automatically registers the trim material with `ApiTrimMaterialProvider` for data generation

## How to use / Configure

Apply the annotation to static fields of type `ResourceKey<TrimMaterial>`:

```java
public final class ModTrimMaterials {
    @GenerateTrimMaterial(
        item = "mymod:custom_ingot",
        color = "#FF6B35",
        itemModelIndex = 0.2F
    )
    public static final ResourceKey<TrimMaterial> CUSTOM_TRIM_MATERIAL = 
        ResourceUtils.createKey(Registries.TRIM_MATERIAL, "custom_trim");
}
```

### Annotation parameters

- **item** (String): The item resource location that serves as the ingredient for this trim material
- **color** (String): The hex color code (in format "#RRGGBB") that determines the trim's appearance
- **itemModelIndex** (float): The model index used for rendering the trim material (typically 0.0F to 1.0F)

## Extension points

The annotation integrates with the Temporal API's strategy system:

- **Strategy implementation**: `GenerateTrimMaterialStrategy` handles the processing logic
- **Provider system**: Uses `ApiTrimMaterialProvider` for data generation
- **Transformer support**: Compatible with `TrimMaterialTransformer` for additional processing

## When to use

Use `@GenerateTrimMaterial` when:

- Creating custom armor trim materials for your mod
- Defining trim materials with specific colors and ingredients
- Automating data generation for armor customization content
- Ensuring consistent trim material configuration across your mod

The annotation is particularly useful for mods with multiple trim materials, as it centralizes trim material configuration and eliminates manual JSON file management while providing full control over the visual and functional properties of armor trims.