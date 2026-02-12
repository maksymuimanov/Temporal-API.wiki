# Register Layer Definition Event

The `@RegisterLayerDefinition` annotation provides a declarative way to register entity model layer definitions for Minecraft entities. This annotation automatically handles the registration of `ModelLayerLocation` and `LayerDefinition` pairs during the entity renderer registration phase, eliminating the need for manual event handler registration.

## Responsibilities / Purpose

The `@RegisterLayerDefinition` annotation is responsible for:
- Automatically registering entity model layer definitions with Minecraft's rendering system
- Managing the relationship between model layer locations and their corresponding layer definitions
- Eliminating manual event handler registration for entity model setup
- Ensuring proper timing of layer definition registration during the entity renderer lifecycle

## How it works

The Register Layer Definition system operates through the following process:

1. **Class Scanning**: The annotation processor scans classes annotated with `@RegisterLayerDefinition`
2. **Field Extraction**: The strategy extracts the `ModelLayerLocation` from the specified field (default: "LAYER_LOCATION")
3. **Method Invocation**: The strategy invokes the specified factory method (default: "createBodyLayer") to obtain the `LayerDefinition`
4. **Registration**: The location-definition pair is stored in `EntityRendererRegisterLayerDefinitionEventHandler.LAYERS`
5. **Event Processing**: During `EntityRenderersEvent.RegisterLayerDefinitions`, all registered pairs are automatically registered with Minecraft

The annotation is processed within the `EntityRendererRegisterLayerDefinitionEventHandlerAnnotationProcessorAdapter` scope, ensuring execution at the correct time in the rendering initialization lifecycle.

## How to use / Configure

### Basic Usage

Apply the annotation to your entity model class using the default field and method names:

```java
@RegisterLayerDefinition
public class ExampleEntityModel<T extends ExampleEntity> extends EntityModel<T> {
    public static final ModelLayerLocation LAYER_LOCATION = new ModelLayerLocation(
        ResourceUtils.createLocation("example_entity"), "main");
    
    private final ModelPart head;
    private final ModelPart body;
    // ... other model parts
    
    public ExampleEntityModel(ModelPart root) {
        this.head = root.getChild("head");
        this.body = root.getChild("body");
        // ... initialize other parts
    }
    
    public static LayerDefinition createBodyLayer() {
        MeshDefinition meshDefinition = new MeshDefinition();
        PartDefinition partDefinition = meshDefinition.getRoot();
        
        // Define your model parts here
        PartDefinition head = partDefinition.addOrReplaceChild("head", 
            CubeListBuilder.create()
                .texOffs(34, 42)
                .addBox(-6.0F, -7.0F, -19.0F, 11.0F, 3.0F, 5.0F, new CubeDeformation(0.0F)),
            PartPose.offset(0.0F, 25.0F, 1.0F));
        
        // ... define other parts
        
        return LayerDefinition.create(meshDefinition, 128, 128);
    }
    
    // ... render and animation methods
}
```

### Custom Configuration

You can customize the field name and factory method name if needed:

```java
@RegisterLayerDefinition(
    fieldName = "CUSTOM_LAYER_LOCATION",
    factoryMethodName = "createCustomLayer"
)
public class CustomEntityModel<T extends CustomEntity> extends EntityModel<T> {
    public static final ModelLayerLocation CUSTOM_LAYER_LOCATION = new ModelLayerLocation(
        ResourceUtils.createLocation("custom_entity"), "main");
    
    public static LayerDefinition createCustomLayer() {
        // Custom layer definition logic
        return LayerDefinition.create(meshDefinition, 64, 64);
    }
}
```

### Annotation Parameters

- **fieldName** (String, default: "LAYER_LOCATION"): The name of the static field containing the `ModelLayerLocation`
- **factoryMethodName** (String, default: "createBodyLayer"): The name of the static method that returns the `LayerDefinition`

## Extension / Customization Points

The Register Layer Definition system can be extended by:

1. **Custom Model Classes**: Create new entity model classes following the same pattern
2. **Alternative Field/Method Names**: Use custom field and method names via annotation parameters
3. **Complex Layer Definitions**: Implement sophisticated layer definition logic in the factory method
4. **Multiple Layers**: Register multiple layer definitions by creating multiple model classes

## When to use

Use `@RegisterLayerDefinition` when:
- Creating custom entity models that need layer definition registration
- You want to eliminate manual event handler registration for entity models
- You need to ensure proper timing of layer definition registration
- You want to follow a declarative approach to entity model setup

Do not use this annotation for:
- Non-entity models or block models (use other appropriate annotations)
- Models that don't require layer definition registration
- Server-side only functionality
- Registration that should happen during different lifecycle phases