
### `ImpromptuObject` ###

Subclass of `DynamicObject` but adds methods so that expected static return type from the wrapped interface can be queried.

### `ImpromptuFactory` ###

Functional base class, used to create fluent factories when wrapped in an interface and no boilerplate.

### `ImpromptuDictionary ` ###

Similar to `ExpandoObject` but is **NOT** sealed and it can work as a proxy to any `IDictionary<string,object>`. Also if wrapped in an interface can return default of the static return type when not set. `ExpandoObject` is performance king, but `ImpromptuDictionary` offers more flexibility, so use appropriately. (FYI using dynamic calls to `ExpandoObject` actually are equal/smidge faster than dynamic calls to a POCO object)

### `ImpromptuForwarder` ###

Abstract class forwards methods/properties/indexers to Target.  Subclass to do extra work on each call.

### `ImpromptuGet` ###

Subclass of `ImpromptuForwarder`. If `ActLike` is used will coerce result to interface. Works great with anonymous types.

### `ImpromptuRecorder`###

Records dynamic invocations on to the recorder and can play back invocations on other objects.