<img src="https://github.com/SAP/sapmachine-manager-for-macos/blob/main/readme_images/sapmachinemanager_banner_github.png" width="879"><br/>

<br/>

>[!NOTE]
>Package creation requires SAP's open-source application _Script2Pkg_ 1.1.0 or later. The latest version of _Script2Pkg_ can be downloaded free of charge from the official [SAP GitHub](https://github.com/SAP/script-to-package-tool-for-macos/releases/latest). 

1. Launch _SapMachine Manager_.
2. Go to **File** > click **Build SapMachine Installer Package**. Alternatively you can press **Cmd + B** to open the following window:

<img src="https://github.com/SAP/sapmachine-manager-for-macos/blob/main/readme_images/package_create_intro.png" width="740">

3. Make sure to read the displayed information before clicking **Next**. 

<img src="https://github.com/SAP/sapmachine-manager-for-macos/blob/main/readme_images/package_create_jvm_select.png" width="740">

4. You can now select, which SapMachine release and type you want to package. Click **Next** to proceed. The following window should open:

<img src="https://github.com/SAP/sapmachine-manager-for-macos/blob/main/readme_images/package_create_mac_select.png" width="740">

5. You can now select, which type of Macs you want to create the package for. Click **Next** to proceed and wait for the process to finish. You will see the following windows pop up:

<img src="https://github.com/SAP/sapmachine-manager-for-macos/blob/main/readme_images/package_create_success.png" width="740"><img src="https://github.com/SAP/sapmachine-manager-for-macos/blob/main/readme_images/package_create_script2pkg.png" width="619">

6. The package will automatically be passed to _Script2Pkg_ for package creation. The source folder of the package is displayed in the Finder, so you can move, change or delete it as you wish. The installer package is stored in the same location and with the same name as the source script. The Finder window opens automatically and will look like the image below:

<img src="https://github.com/SAP/sapmachine-manager-for-macos/assets/160166738/05e2b981-eb06-4899-9e38-cdd2233b6373" width="500">


Have a look below to see how the process of creating a SapMachine installer package looks like:

![](https://github.com/SAP/sapmachine-manager-for-macos/blob/main/readme_images/PackageGif.gif)








