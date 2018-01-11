# Uninstall
Sometimes, things go wrong. 
We encourage you to first log an [issue](https://github.com/altimesh/hybridizer-basic-samples/issues/new), and to contact us by email at "contact - at - altimesh.com".

## Standard procedure
Visual Studio natively provides a way to disable and remove extensions. Here are the steps to complete to remove Hybridizer Essentials from Visual Studio:
1. Go to Tools->Extensions and updates:

![](http://www.altimesh.com/wp-content/uploads/2018/01/extensions-and-updates.png)

2. Click on Uninstall/Disable button:

![](http://www.altimesh.com/wp-content/uploads/2018/01/uninstall-from-visual-studio.png)

3. Restart Visual Studio. 
## Emergency
Sometimes the steps above don't work. Fortunately there is another way to remove Hybridizer Essentials. This is not officially supported by Microsoft, and we can't give any warranty this won't break your Visual Studio even further, so we strongly encourage to follow the steps below only if you really need to. 

### Visual Studio 2017
1. Close Visual Studio
2. Open regedit.exe and search for the key HKCU\Software\ALTIMESH\Hybridizer

![](http://www.altimesh.com/wp-content/uploads/2018/01/hybridizer-registry-keys.png)

3. Double click the string "vsixInstallPath.15.0" and copy the value (which is a directory name)

4. Delete this directory

### Visual Studio 2015 and earlier
1. Close Visual Studio
2. As for Visual Studio 2017, search for the registry key HKCU\Software\ALTIMESH\Hybridizer\vsixInstallPath.xx.0, where xx is the Visual Studio version (11 for 2012, 12 for 2013 and 14 for 2015). 
3. Delete the directory pointed by this registry key. 
4. Search for the registry key Computer\HKEY_CURRENT_USER\Software\Microsoft\VisualStudio\xx.0\ExtensionManager\EnabledExtensions, and delete the string Altimesh.HybridizerExtension.Essentials.xxx

![](http://www.altimesh.com/wp-content/uploads/2018/01/visual-studio-extensions-registries.png)

5. Do the same thing in Computer\HKEY_CURRENT_USER\Software\Microsoft\VisualStudio\14.0\ExtensionManager\PendingDeletions

