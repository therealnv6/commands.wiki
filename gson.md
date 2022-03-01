# Initial Setup
It is recommended to follow the [gradle](https://github.com/devrawr/commands/wiki/gradle) or [maven](https://github.com/devrawr/commands/wiki/maven) build tool guide.

# Setting up `JSON/GSON` reading/writing
```kotlin
ConfigCreator
    .initialize<GsonFileReader, GsonFileWriter>() // you can use this if there's no available handler for the reader/writer combination
    .initializeWithHandler<GsonFileHandler>() // this is recommended to use, instead of the one above. this automatically sets the naming scheme, etc.
``` 

# Writing your first configuration class
```kotlin
object ExampleConfig
{
    // will be stored under NOT_IMPLICITLY_NAMED, as long as the SnakeCaseNamingScheme is used.
    var notImplicitlyNamed = "hey"

    // will be stored under ACTUALLY_IMPLICITLY_NAMED, this overrides all naming scheme rules.
    @Path("ACTUALLY_IMPLICITLY_NAMED")
    var implicitlyNamed = "hey"
}
```

# Creating/Loading your configuration class
```kotlin
ConfigCreator
    .create<ExampleConfig>("example.json")
```