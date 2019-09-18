Welcome to the YamiEngine wiki!

# Events
You can only subscribe to an event from a class. This is done like this:
`EventManager::Get().Subscribe(<Pointer to class>, <Pointer to function callback>, <Level of which this will be called>);`

To unsubscribe you write:
`EventManager::Get().Unsubscribe(<Pointer to class>, <Pointer to function callback>);`

To publish an event you call the function `Publish()` from **EventManager**, like this:
`EventManager::Get().Publish(<Pointer to event>, <Level of calling>);`
