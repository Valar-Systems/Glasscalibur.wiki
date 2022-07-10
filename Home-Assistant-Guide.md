To control Glasscalibur with Home Assistant, follow this guide.

Be sure that some kind of text editor is installed. We will use the simple File Editor. 

To install File Editor, go to **Settings **--> **Add-ons** --> **Add on store** (blue button bottom right corner).

Search and install "File Editor"

In the left panel, click File Editor and navigate to the configuration.yaml file.

Add the following lines. If "homeassistant" already exists, only add the "packages" line.

```
homeassistant:
  packages: !include_dir_named packages
```