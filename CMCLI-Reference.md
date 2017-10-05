I use this page to track the commands that can be used in `cmcli`

all paramters that are bold can occur in any non-specific order after all other parameters but always are followed by a associated value </br>

Example: 
**`name :value: guid :guid:`** 

Can be:        `name "test name" guid "1223sdfg5gd34fsdg5674"</br>`

Or can be:     `guid "1223sdfg5gd34fsdg5674" name "test name"</br>`

Result will be the same

|**Command**|**Description**|**example**|
|-|-|-|
|`cmstate beverage add `**`name :name: amounttime :amounttime: [alcvol :alcvol:]`**``|creates a new recipe|`cmcli cmstate beverage add name "Havana" amounttime 1 alcvol 40`|
|`cmstate beverage delete `**`guid :beverage_guid:`**``|Deletes a beverage (`remove` can be used as alis for `delete`)|`cmcli beverage delete guid _guid_for_cola_`|
|`cmstate create`|Initializes a new cmstae file. Overrides existing file if one exsist|`cmcli cmstate create`|
|`cmstate print`| Print the full cmstate to the console|`cmcli print`|
|<a href="https://github.com/kahmannf/CocktailMixerCommunicator/wiki/Command:-cmstate-print-%5Barguments%5D">`cmstate print [argument(s)]`</a>| prints the specified objects to the console|`cmcli cmstate print recipes`|
|`cmstate recipe add `**`name :name: b0 :guid: :amount: [b1 :guid: :amount:] [b2....] [bn :guid: :amount:]`**``|creates a new recipe|`cmcli cmstate recipe add "Havana Cola" b0 _guid_for_havana_ 40 b1 _guid_for_cola 120`|
|`cmstate recipe change :change_operation: [arguments]`|changes a recipe|`cmcli cmstate recipe change name old "Havana Cola" new "Really nice Havana Cola"`|
|`cmstate recipe delete :recipename:`|deletes the recipe|`cmcli cmstate recipe delete "Havana Cola"`|
|`cmstate supply clearall`|clears all supplyslots|`cmcli cmstate supply clearall`|
|`cmstate supply clearslot `**`slot :slotid:`**``|clears the specified slot|`cmcli cmstate supply clearslot slot 0`|
|`cmstate supply setslot `**`slot :slodid: guid :beverage_guid:`**``|associates the specified beverage to the specified slot|`cmcli cmstate supply setslot slot 0  guid _guid_for_cola_`|
|`config`| Prints the current configuration to the console|`cmcli config`|
|<a href="https://github.com/kahmannf/CocktailMixerCommunicator/wiki/Command:-config-set-:property:-:value:">`config set :property: :value:`<a/>| sets the specified configuration-item to the given value| `cmcli config set comport COM5`|
|`order `**`cname :recipename:`**``| send a request for the specified recipe through the serial port |`cmcli order cname "Havana Cola"` ("Havana Cola" has to be defined)|
|`order `**`b0 :guid: :amount: [b1 :guid: :amount:] [b2....] [bn :guid: :amount:]`**``| Takes pairs of beverage guids and amounts. Creates a request and sends it through the serial port|`cmcli order b0 _guid_for_havana_ 40 b1 _guid_for_cola 120`|
|`reset`|tries to close all slots. use if cmcli crashes during execution and a slot stays open|`cmcli reset`|

