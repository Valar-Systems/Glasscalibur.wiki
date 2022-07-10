To control Glasscalibur with Home Assistant, follow this guide.

Be sure that some kind of text editor is installed. We will use the simple File Editor. 

To install File Editor, go to **Settings** --> **Add-ons** --> **Add on store** (blue button bottom right corner).

Search and install "File Editor"

In the left panel, click File Editor and navigate to the configuration.yaml file.

Add the following lines. If "homeassistant" already exists, only add the "packages" line.

```
homeassistant:
  packages: !include_dir_named packages
```

Next click on **Browse Filesystem**

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/browse-filesystem.jpg)

Create a new folder by clicking **New Folder**

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/new-folder.jpg)

Name your folder "packages"

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/packages-folder.jpg)

Navigate to the packages folder

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/packages-folder-nav.jpg)

Create a new file and name it something that reflects the location of the device. **Be sure to add the ".yaml" file extensions!!**

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/new-file.jpg)



![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/new-window.jpg)

