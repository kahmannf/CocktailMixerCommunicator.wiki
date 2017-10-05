CMCLI (CocktailMixer-Command-Line-Integration) is a .exe .NET file which can be used to send serial data throug a serial port. The port can be configured. It allows to make changes to the CMState file and can be used to create new Beverages, Recipies or configure the SupplySlots.</br>
Check out the refrence.

## Basic setup

1. Compile the sources
2. put all binaries including the .exe file into a folder
3. Open your commandline of trust and switch into the cmcli directory
4. Configure cmcli (check <a href="https://github.com/kahmannf/CocktailMixerCommunicator/wiki/Command:-config-set-:property:-:value:">this</a> page)
5. Create an empty cmstate file (`cmcli cmstate create`)
6. Costumization: create some beverages and recipies to be able to order drinks OR download the example CMStateFile and replace it with yours (no file provided yet)