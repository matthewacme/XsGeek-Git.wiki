## Store Deployment

### Creating a msixbundle from seperate msix files

Because the previous system for creating store packages used the MSIXBUNDLE format, for distribution of MRw, the store requires the same format for any updates. Unfortunately, the current system for creating the MSIXBUNDLE is not working in WinUI Store Packaging system. so need to do a few extra manual steps to pull it off.

1. Run the Package and Publish menu function for the project in Visual Studio.
   1. Select the __Create App Packages...__ sub-menu
   2. Select the x86, x64, & arm64 RELEASE build
   3. Make sure the __Generate app bundle:__ is set to __Never__
   ![make sure the Generate app bundle is set to never](images/Create-App-Packages-Dialog.png)
2. This will create the seperate folders for the install files in the `AppPackages\<appId>` folder.
   1. In the format of `C:\src\xsgeek\git\XSGeek-WinUI\Presentation\Deployables\AppPackages\<appId>\XSGeek.Windows[.<appId>]_<ver>_<arch>_Test\XSGeek.Windows[.<appId>]_<ver>_<arch>.msix`
3. Create a new folder under the AppPackages\Ad directory and name it the same as `v<ver>` from name of the MSIX files.
   1. i.e, if the file are named `XSGeek.Windows.AdFree_10.0.6.0_ARM64.msix`, the new folder would be named `v10.0.6`
4. ~~Copy the three MSIX files from the various Architecture folders into the new folder.~~
5. ~~Run the following is the commands to create the MSIXBUNDLE:~~

### Modify the manifest files

Currently the store is doing a prelim sanity check and not allowing for a package that was created using any build sdk prior to `10.0.22621.3233 (WinBuild.160101.0800)`, pending an update from the MS Store folks. So we need to fool it by manually editing the manifest.

>There is a one time need to install the MSIX Packaging Tool. Instructions for download and install are at [MSIX Packaging Tool Learn Article](https://learn.microsoft.com/en-us/windows/msix/packaging-tool/tool-overview#install).

1. Locate each of the separate MSIX files in their individual folder
1. Right Mouse click on them and select the `Edit with MSIX Packaging Tool`
   ![right mouse and select Edit with MSIX Packaging Tool](images/StorePackageCreation/rightmouse-edit.png)
1. It should open on the `Package information` tab, if not select that tab
1. Scroll down the page and find the `Manifest file` section and click on the `Open file` button
   ![Click Open file button on the package information tab](images/StorePackageCreation/OpenFile.png)
1. The file will open in Notepad
1. Scroll down to the bottom and find the line

   `<build:Item Name="makepri.exe" Version="10.0.26100.1742 (WinBuild.160101.0800)" />`

1. Replace the line with

   ```xml
    <build:Item Name="makepri.exe" Version="10.0.22621.3233 (WinBuild.160101.0800)" />
   ```

1. Save the file and close notepade
1. Click on the `Save` button
1. The system will ask you if you want to increment the build version. Select No
      ![Click on No, don't increment](images/StorePackageCreation/NoIncrement.png)
1. Save the file in the new directory you created in the previous step.
   - NOTE I: With the arm64 file, for some reason, the tool changes the architecture suffix in the name and wants to save the file with an x86 architecture notation. __Be sure to correct this mistake__
   - NOTE II: The proposed file save will also have attached the MS Package id to the end of the string, after the architecture notation, and before the `.msix`
     - `xsgeek.CortanaAdFree_10.1.0.0_x86__hgk1kwjkxrdv0.msix`
     - Remove the `__somestringid` when saving the file

### Set Working Directory

First thing is to set the working directory to the location of the Windows Kit that the app is targetting. As of 5 Sep 2024, that value is 10.0.22621.0

```cmd
cd C:\Program Files (x86)\Windows Kits\10\bin\10.0.22621.0\x86
```

Then run the commandline for the <appId\> you are targetting, don't forget to replace the two instances of `<ver>` in the commands below.

### Ad version

```cmd
makeappx.exe bundle /d C:\src\xsgeek\git\Cortana-WinUI\Presentation\Deployables\AppPackages\Ad\v`<ver>` /p C:\src\xsgeek\git\Cortana-WinUI\Presentation\Deployables\AppPackages\Ad\Cortana.Windows_v`<ver>`.msixbundle
```

### Ad-Free Version

```cmd
makeappx.exe bundle /d C:\src\xsgeek\git\Cortana-WinUI\Presentation\Deployables\AppPackages\AdFree\v`<ver>` /p C:\src\xsgeek\git\Cortana-WinUI\Presentation\Deployables\AppPackages\AdFree\Cortana.Windows.AdFree_v`<ver>`.msixbundle
```

#### Latest Version

`<PackageReference Include="Microsoft.Windows.SDK.BuildTools" Version="10.0.26100.1" />`

#### Version for Store submission

`<PackageReference Include="Microsoft.Windows.SDK.BuildTools" Version="10.0.22621.3233" />`

This was true as of August 2024. But should be tested regularly to see if the newest build tools are supported yet in the store.
