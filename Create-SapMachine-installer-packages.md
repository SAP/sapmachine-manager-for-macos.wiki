![SapMachine Manager Banner](https://github.com/SAP/sapmachine-manager-for-macos/blob/main/readme_images/banner.png)

<br/>

_Note_: Package creation requires SAP's open-source application _Script2Pkg_ 1.1.0 or later. _Script2Pkg_ can be downloaded free of charge from the official [SAP GitHub](https://github.com/SAP/script-to-package-tool-for-macos). 
_SapMachine_ Manager can be deployed via MDM. App settings can be updated and managed through MDM as well, which is a useful feature, especially for Mac admins.

1. Launch _SapMachine Manager_.
2. Go to **File** > click **Build SapMachine Installer Package**. Alternatively you can press **Cmd + B** to open the following window:

<img src="https://github.com/SAP/sapmachine-manager-for-macos/assets/160166738/78d0bf0c-30e3-408a-a0be-6f3da7a535dd" width="400">

3. Make sure to read the displayed information before clicking **Next**. 

<img src="https://github.com/SAP/sapmachine-manager-for-macos/assets/160166738/9062ce23-521b-42ae-8ca5-2cac90360f6e" width="400">


4. You can now select, which SapMachine release and type you want to package. Click **Next** to proceed. The following window should open:

<img src="https://github.com/SAP/sapmachine-manager-for-macos/assets/160166738/49f86119-1a60-483a-9f24-fe8ef2beb944" width="400">

5. You can now select, which type of Macs you want to create the package for. Click **Next** to proceed and wait for the process to finish. You will see the following windows pop up:

<img src="https://github.com/SAP/sapmachine-manager-for-macos/assets/160166738/57966271-b5c5-41f7-8c28-38af912f3d72" width="400">

<img src="https://github.com/SAP/sapmachine-manager-for-macos/assets/160166738/4209ed40-521c-4deb-ae13-9d5f1110d5b7" width="400">

6. The package will automatically be passed to _Script2Pkg_ for package creation. The source folder of the package is displayed in the Finder, so you can move, change or delete it as you wish. The installer package is stored in the same location and with the same name as the source script. The Finder window opens automatically and will look like the image below:

<img src="https://github.com/SAP/sapmachine-manager-for-macos/assets/160166738/05e2b981-eb06-4899-9e38-cdd2233b6373" width="500">


Have a look below to see how the process of creating a SapMachine installer package looks like:

![](https://github.com/SAP/sapmachine-manager-for-macos/blob/main/readme_images/PackageGif.gif)








