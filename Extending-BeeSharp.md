BeeSharp provides a number of utilities to allow developers to integrate their own hive protocol json models into BeeSharp.

To create a new extension, that only adds basic json components, refer to BeeSharp.PeakD as an example implementation.

To create a new extension that also adds its own Director(s), refer to BeeSharp.HiveEngine as an example implementation.

# Directors and Attributes

Directors are a mechanism to resolve ambiguous components during serialization. When the JsonSerializer reaches an ambiguous component, the CustomJsonConverter will consult it's according director for further reference.

Directors are found inside the ApiComponents > ApiModels > JsonConverter subdirectories, with the DirectorRegistry found under DirectorComponents subdirectory (Directors are registered in the DirectorRegistry during BeeSharpInitialization by BeeSharpDefaultInitializer > ContainerConfig > DirectorManager).

Directors use Attributes (and reflection over all assemblies of BeeSharp and extensions) to identify components that they manage.

Let's look at an example: All BroadcastOperations have to register to the BroadcastOpDirector (ApiComponents > ApiModels > JsonConverter > BroadcastOp > BroadcastOpDirector). When looking at the account_create operation (ApiComponents > ApiModels > BroadcastOp > broadcast_op_account_create), it uses the BroadcastOp-Attribute providing it's operationName. The BroadcastOpDirector will pick up all classes using the BroadcastOp-Attribute and VirtualBroadcastOp-Attribute on initialization and register their type with their operationName.

On deserialization, the OperationJsonConverter (ApiComponents > ApiModels > JsonConverter > BroadcastOp > OperationJsonConverter) can then use the BroadcastOpDirector to deserialize the json Api response.

Attributes can be found in the ApiComponents > ApiModels > JsonConverter > Annotations directory.

# Json Wrappers

Since C# is statically typed, types cannot switch within the same model, i.e. a json property has to be an int, decimal, string but cannot be all of them at the same time. The same goes for different syntax variations, like custom json somtimes being a string (enclosed in quotes) and sometimes not, or types being lists for multiple elements or the type for one.

This creates a few conflicts with the ambiguity many hive component types have (at least the json returned by Api Nodes or custom json).

BeeSharp therefore includes multiple type wrappers to address those issues.

* DecimalOrStringModel (ApiComponents > ApiModels)
* NumberOrStringModel (ApiComponents > ApiModels)
* FeeModelOrStringModel (ApiComponents > ApiModels > BroadcastOps)
* ArrayShapedCustomJsonModel (ApiComponents > ApiModels > BroadcastOps > CustomJson)
* ObjectListOrObjectWrapperModel (ApiComponents > ApiModels > BroadcastOps > CustomJson)

This list may however not cover all needs required when building your own extensions.