### Content Directory
The default permissions assigned to the `IIS_IUSRS` group on the `inetpub\wwwroot` folder are needed for the website to run. This occurs automatically when the `MasterPortal` folder is stored as a subfolder of `inetpub\wwwroot`. When the `MasterPortal` folder is not located inside the `inetpub\wwwroot` folder, assign `Read & execute`, `List folder contents`, and `Read` permissions to the `IIS_IUSRS` group:

![image](https://user-images.githubusercontent.com/10599498/36940069-9d8e925a-1f01-11e8-938a-32f752c101c5.png)

### App_Data Folder
[Self-hosted_Installation_Guide_for_Portals.pdf](https://www.microsoft.com/en-us/download/details.aspx?id=55789) mentions steps to secure the `App_Data` folder, but doesn't specify exactly what permissions to use.

Several folders are created within the `App_Data` folder at run time, and additional permissions need to be assigned to this folder for creating, updating, and deleting files and folders within it. Assign `Modify` and `Write` permissions to the `IIS_IUSRS` group:

![image](https://user-images.githubusercontent.com/10599498/36940109-95a8b93e-1f02-11e8-9aea-07a6168e30f9.png)
