This page contains a list of Arguments you can use with the cmstate print command

|Argument|Description|Example|
|-|-|-|
|`all`|Prints all properties of the CMState to the console. You can also specify no further argument to do that|`cmcli cmstate print`, `cmcli cmstate print all` |
|`beverage name :name: / guid :guid:`|Prints information about a single beverage to the console|`cmcli cmstate print beverage name "Coca Cola"`|
|`beverages`|Prints information abut all known beverages to the console|`cmcli cmstate print beverages`|
|`recipe name :name:`|Print inforamtion about one recipe to the console|`cmcli cmstate print recipe "Havana Cola"`|
|`recipies`|Print information about all known recipies to the console|`cmcli cmstate print recipies`|
|`supply slot :sotid:`|Prints information about one slot to the console|`cmcli cmstate print supply slot 3`|
|`supplies`|Prints information about all slot to the console|`cmcli cmstate print supplies`|