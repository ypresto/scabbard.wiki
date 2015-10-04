### TL;DR

- Implement `ComponentFacotry`.
- Mark your components with `Scabbard***Component` interface.
- (Optional) Wrap helper to cast to actual component type from
  `Scabbard***Component`.
- Call helper methods from `Application#onCreate(Bundle)`, like
  `ComponentHelper.createApplicationComponent(this, new MyComponentFactory()).inject(this);`
- Call helper methods from other `onCreate()`, like
  `ComponentHelper.createActivityComponent(this).inject(this);`

### 1. Make your components extend `Scabbard***Component` marker interfaces.

```java
public interface MyActivityComponent extends ScabbardActivityComponent {
```

### 2. Implement `ComponentFactory` to provide Dagger components.

```java
public class MyComponentFactory implements ComponentFactory {
    @Override
    public ScabbardApplicationComponent createApplicationComponent(Application application) {
        return DaggerMyApplicationComponent.create();
    }

    @Override
    public ScabbardActivityComponent createActivityComponent(ScabbardApplicationComponent applicationComponent, Activity activity) {
        return ((MyApplicationComponent) applicationComponent).createActivityComponent();
    }

    ...
```

### 3. Create ComponentHelper for casting.

This library uses marker interface for component return types, as actual component types are created by app developer.
It is more convenient if you create helper class which delegates to methods of `Scabbard` class and casts to actual components.

```java
public class ComponentHelper {
    public static MyApplicationComponent createApplicationComponent(Application application) {
        return (MyApplicationComponent) Scabbard.createApplicationComponent(application);
    }

    ...
```

### 4. Call `ComponentHelper.createApplicationComponent(Application, ComponentFactory)` from `Application#onCreate()`


```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        // NOTE: You can replace ComponentFactory to mock injected instances during test.
        ComponentHelper.createApplicationComponent(this, new MyComponentFactory()).inject();
        super.onCreate();
        ...
    }
```

### 5. Call helper methods from various onCreate().

```java
    @Override
    public void onCreate(Bundle savedInstanceState) {
        ComponentHelper.createFragmentComponent(this).inject(this);
        super.onCreate(savedInstanceState);
        ...
    }
```