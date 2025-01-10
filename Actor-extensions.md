### Mapping events in **Actor**

When mapping events it's recommened to use extention `mapEvents` from **Actor.kt**. This is required to handle command result logging.

Examples:

```kotlin
fun execute(command) = when (command) {
  is CommandWithoutResult -> repository.doSomething()
    .mapEvents() // will ignored all events
  is CommandWithImportantResult -> repository.doSomethingElse()
    .mapEvents(Internal::OnCommandSuccess, Internal::OnCommandError) // map success and error event
  is CommandWithImporantSuccess -> repository.doAnotherThing()
    .mapEvents(eventMapper = Internal:OnAnotherCommandSuccess) // only success event
  is CommandWithImportantError -> repository.doOneMoreThing()
    .mapEvents(errorMapper = Internal::OnOneMoreCommandError) // only error event
}
```

### Debounce + Switch

To implement debounce and switch behavior (like switchMap from RxJava) inside **Actor** you can use `Flow.switch()` operator, which can accept optional delay.

Capabilities:

- Unsubscribe from previous command execution when the next one starts

```kotlin
private const val SWITCH_KEY = "SWITCH_KEY"

fun execute(command: SomeCommand) = when (command) {
  is Command -> flow { emit(repository.action()) }
    .switch(SWITCH_KEY)
    .mapEvents()
}
```

- Execute only one command of two type at each moment in time and cancel all the other onces.

```kotlin
// Note: the same switch key for both commands
private const val SWITCH_KEY = "SWITCH_KEY"

fun execute(command: SomeCommand) = when (command) {
  is FirstCommand -> repository.actionFlow().switch(SWITCH_KEY).mapEvents()
  is SecondCommand -> repository.actionFlow().switch(SWITCH_KEY).mapEvents()
}
```

- switch for two different commands

```kotlin
private const val SWITCH_KEY_1 = "SWITCH_KEY_1"
private const val SWITCH_KEY_2 = "SWITCH_KEY_2"

fun execute(command: SomeCommand) = when (command) {
  is FirstCommand -> flow { emit(repository.action()) }
     .switch(SWITCH_KEY_1)
     .mapEvents()
  is SecondCommand -> flow { emit(repository.action()) }
     .switch(SWITCH_KEY_2)
     .mapEvents()
}
```