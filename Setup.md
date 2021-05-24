# Addressables

After installing the package from the package manager you will need to create the files to work with Addressables. 

![](img/OpenAddressablesFirstTime.png)

The addressables system will ask you to create the settings files.

![](img/CreteAddressableSettings.png)

You'll see that it has created a folder called AddressableAssetsData on the Assets folder. Every Unity Addressable setting can be found within this folder. We will afterwards create additional folders for the Whatever Devs setup.

If you want to open the Addressables Groups window again you can also do it by clicking on the AddressableAssetSettings scriptable and then on Manage Groups.

![](img/ReopeningGroups.png)

Now, we will create a new folder on our data folder for our scriptables, we can call it SceneManagement/Addressables. On this folder we will create an AddressablesManager, an AddressableVersionDependence library and an AddressablesBuilder. We will also create an installer for the AddressablesManager on our DI folder. Of course, the installer should reference the AddressableManager and then be added to the project context. Keep in mind that for the system to work, you will also need a WhateverDev's Core version scriptable and its installer added to the project context.

![](img/FolderSetup.png)

The Addressable Version Dependence library needs a reference to the Version scriptable. After setting it you will see an inspector with a settings button.

![](img/EmptyVersionDependence.png)

If you see a ui that tells you to create a manifest for a default group, that group may not be correctly ignored. It should of course be ignored because you shouldn't actually create any addressables on the default group. You can see the name of the default group on the Addressables Groups window and can add it to the Version Dependence settings so it will be ignored. You can do the same in the future for any groups you want to ignore.

![](img/AddingGroupsToIgnored.png)

After that, you should only see the settings button and that scriptable is ready to go.

The other one you need to setup is the Addressable Manager, which is the one that will handle the addressables in runtime. It just needs a reference to the Version Dependence Library.

![](img/AddresableManagerSetup.png)

After this, you are setup and ready to [work with addressables](https://github.com/WhateverDevs/SceneManagement/wiki/Working-with-Addressables).

# Scene Management