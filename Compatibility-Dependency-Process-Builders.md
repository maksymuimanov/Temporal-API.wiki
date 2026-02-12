# Compatibility Dependency Process Builders

The compatibility dependency process builders provide a fluent API for managing mod dependencies and executing processes conditionally based on whether required mods are loaded. These builders enable both synchronous and asynchronous execution of dependency-aware processes, making it easy to create optional mod integrations.

## Responsibilities / Purpose

The dependency process builders are responsible for:
- **Dependency Checking**: Verifying if required mods are loaded before executing processes
- **Conditional Execution**: Running processes only when dependencies are satisfied
- **Fluent API**: Providing a builder pattern for easy configuration
- **Async Support**: Supporting both synchronous and asynchronous execution modes
- **Error Handling**: Managing missing dependencies and execution errors gracefully
- **Thread Management**: Handling thread pool lifecycle for async operations

## How it works

The dependency process system operates through the following steps:

1. **Dependency Specification**: Define required mod IDs that must be present
2. **Process Registration**: Add processes that should execute when dependencies are satisfied
3. **Dependency Validation**: Check if all required mods are loaded using `ModList.get().isLoaded()`
4. **Conditional Execution**: Execute processes only if all dependencies are present
5. **Execution Mode**: Run processes synchronously or asynchronously based on builder type
6. **Resource Management**: Clean up thread pools and handle errors appropriately

The builders use a fluent interface that allows chaining multiple processes and dependency groups.

## How to use / Configure

### SimpleDependencyProcessBuilder

Executes processes synchronously when dependencies are satisfied.

```java
// Basic usage with single dependency
SimpleDependencyProcessBuilder.create("temporalapi")
    .addProcess(() -> ApiMod.LOGGER.info("hello"))
    .addProcess(() -> ApiMod.LOGGER.info("world :D"))
    .build();

// Multiple dependencies
SimpleDependencyProcessBuilder.create("mod1", "mod2", "mod3")
    .addProcess(() -> initializeIntegration())
    .addProcess(eventHandler::handle)
    .build();

// Chaining multiple dependency groups
SimpleDependencyProcessBuilder.create("mod1")
    .addProcess(() -> setupMod1Integration())
    .startNext("mod2", "mod3")
    .addProcess(() -> setupMod23Integration())
    .build();
```

### AsyncDependencyProcessBuilder

Executes processes asynchronously using a thread pool when dependencies are satisfied.

```java
// Default thread pool (3 threads)
AsyncDependencyProcessBuilder.create("temporalapi")
    .addProcess(() -> ApiMod.LOGGER.info("I am async: 1"))
    .addProcess(() -> ApiMod.LOGGER.info("I am async: 2"))
    .build();

// Custom thread pool size
AsyncDependencyProcessBuilder.create((byte) 5, "temporalapi")
    .addProcess(() -> heavyComputation1())
    .addProcess(() -> heavyComputation2())
    .build();

// Custom thread pool
ExecutorService customPool = Executors.newCachedThreadPool();
AsyncDependencyProcessBuilder.create(customPool, "temporalapi")
    .addProcess(() -> asyncTask1())
    .addProcess(() -> asyncTask2())
    .build();

// Non-terminable thread pool (keeps pool alive after execution)
AsyncDependencyProcessBuilder.create(customPool, false, "temporalapi")
    .addProcess(() -> reusableAsyncTask())
    .build();
```

### Using Event Handlers

Both builders support adding event handlers as processes:

```java
// Simple execution
SimpleDependencyProcessBuilder.create("jei")
    .addProcess(jeiIntegrationHandler)
    .build();

// Async execution
AsyncDependencyProcessBuilder.create("jade")
    .addProcess(jadePluginHandler)
    .build();
```

### DependencyFunction Interface

The `DependencyFunction` is a functional interface for simple callbacks:

```java
// Lambda expression
DependencyFunction callback = () -> {
    // Integration logic here
    setupModIntegration();
};

// Method reference
DependencyFunction callback = this::setupIntegration;

// Event handler conversion
DependencyFunction callback = (DependencyFunction) eventHandler::handle;
```

## Builder Methods

### Common Methods

- **addProcess(EventHandler)**: Add an event handler as a process
- **addProcess(DependencyFunction)**: Add a callback function as a process
- **startNext(String, String...)**: Finish current group and start new dependency group
- **build()**: Execute all registered processes for current dependency group

### AsyncDependencyProcessBuilder Specific Methods

- **create(String, String...)**: Create with default thread pool (3 threads)
- **create(byte, String, String...)**: Create with custom thread pool size
- **create(ExecutorService, String, String...)**: Create with custom thread pool
- **create(ExecutorService, boolean, String, String...)**: Create with custom pool and termination setting

## Configuration Options

### Thread Pool Configuration

```java
// Default: 3 fixed threads, auto-termination
AsyncDependencyProcessBuilder.create("modid");

// Custom thread count: 5 fixed threads, auto-termination
AsyncDependencyProcessBuilder.create((byte) 5, "modid");

// Custom executor: your thread pool, auto-termination
AsyncDependencyProcessBuilder.create(customExecutor, "modid");

// Custom executor with manual termination control
AsyncDependencyProcessBuilder.create(customExecutor, false, "modid");
```

### Timeout Configuration

The async builder uses a default timeout of 30 seconds for thread pool termination. This can be modified by extending the class or using a custom executor.

## Extension / Customization Points

The dependency process system can be extended by:

1. **Custom Builders**: Extend `AbstractDependencyProcessBuilder` for specialized behavior
2. **Custom Executors**: Provide custom `ExecutorService` implementations
3. **Process Wrappers**: Create custom process wrappers for complex operations
4. **Dependency Validation**: Override dependency checking logic for custom requirements
5. **Error Handling**: Implement custom error handling and recovery mechanisms

## When to use

Use dependency process builders when:
- Creating optional mod integrations that should only activate when specific mods are present
- Setting up compatibility layers with other mods
- Executing initialization tasks that depend on external mods
- Running async operations for mod integrations
- Managing complex dependency chains between multiple mods
- Implementing graceful degradation when optional mods are missing

Do not use these builders when:
- Dependencies are required for core functionality (use proper mod dependencies instead)
- Simple conditional logic is sufficient
- Performance overhead is critical
- Dependencies are not mod-related

## Best Practices

- **Granular Dependencies**: Use specific mod IDs rather than broad categories
- **Error Handling**: Wrap integration code in try-catch blocks within processes
- **Async Usage**: Use async builders for heavy computations or I/O operations
- **Resource Management**: Let the framework manage thread pools when possible
- **Logging**: Include appropriate logging for dependency status and integration results
- **Testing**: Test both with and without dependencies present

## Framework Integration

The dependency process builders integrate with:
- **NeoForge ModList**: For dependency checking using `ModList.get().isLoaded()`
- **Event Handlers**: Direct support for `EventHandler` instances
- **Temporal API Logging**: Uses `ApiMod.LOGGER` for consistent logging
- **Thread Management**: Proper cleanup of thread resources