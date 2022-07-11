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

Create a new file 

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/new-file.jpg)

Name it something that reflects the location of the device. **Be sure to add the ".yaml" file extensions!!**

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/new-window.jpg)

Open the file and paste the following:

```
cover:
  - platform: command_line
    covers:
        kitchen_window_opener:
          command_open: curl http://192.168.86.24:8080/position?percent=100
          command_close: curl http://192.168.86.24:8080/position?percent=0
          command_state: curl http://192.168.86.24:8080/settings
          value_template: >
            {% if value_json.percent_position > 50 %}
            0
            {% else %}
            100
            {% endif %}
          friendly_name: Kitchen Window
          unique_id: 06eae6d7-3202-4c54-8a3a-b3f0c5a5fe1b
```

Update the **IP address** to your device's address in all three places

Update the **friendly_name **to something you will recognize when using Home Assistant.

Update the **unique_id** to a unique value. To do that, go [here](https://www.guidgenerator.com/online-guid-generator.aspx), click Generate some GUIDs and paste this value into the unique_id field.

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/generate-guid.jpg)

Save the file.

For additional devices, create a new .yaml file in the packages folder and follow the same steps above.

### Restart

After changing your configuration you always need to restart the device.

Go to **Developer Tools** --> **YAML** --> **RESTART**

Let's make sure we can see our newly added device

Go to **Developer Tools** --> **STATES** --> find your new device. It should begin with **cover.**

Click on the **circled i**

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/states.jpg)

Click the gear icon to open device settings

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/state-settings.jpg)

Update the settings to the following image:

Create a name for the device

Set **Show as** to "Awning". Do this so the icons show up as horizontal and not vertical to open/close.

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/entity-update.jpg)

You can now add this device to your UI. 

Go to Overview --> Click the kebab icon --> Edit Dashboard

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/edit-ui.jpg)

Click **ADD CARD**

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/add-card.jpg)

Click on **Entity**

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/select-entities.jpg)

Find the device and update the following fields.

![](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/card-info.jpg)

Your device is now added to your home screen!

Be sure to check out the Google Nest Thermostat integration to automate your windows and HVAC together.





