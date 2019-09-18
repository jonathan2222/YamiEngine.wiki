Welcome to the YamiEngine wiki!

### Events
You can only subscribe to an event from a class. This is done like this:
`EventManager::Get().Subscribe(this, %MyClass::MyFunction, level);`

To unsubscribe you write:
`EventManager::Get().Unsubscribe(&myClassInstance, %MyClass::MyFunction);`

To publish an event you call the function **Publish()** from **EventManager**, like this:
`EventManager::Get().Publish(&myEvent, level);`
