# Dedupe This!
## Demo
(scroll down for instructions)    
![demo](img/demo.gif)

## Using the Mod
You can find the module in the Settings sidebar:    
![sidebar-button](img/sidebar_button.png)

After clicking the button the **Dedupe This!** form should open:    
![form](img/main_window.png)

Start by selecting an entity and then a folder:    
![folder_select](img/folder_select.png)

The folder preview will show up automatically:    
![folder_preview](img/folder_preview.png)

Select a deduping criteria and click `Preview` to see a Dedupe preview:    
![dedupe_preview](img/dedupe_preview.png)

Finally click Dedupe! to dedupe the folder. You will receive a warning prompt before the dedupe processes:    
![warning](img/warning.png)

If the process is successful you should see the changes reflected in your sidebar:    
![deduped_folders](img/deduped_folder_layout.png)

### Criteria
Currently the module has two `Simple` criteria: `Name` and `Img`.

Alternately you can select `Advanced` and enter a dot-notated property path to use as a criteria.

For example if you wanted to dedupe Actors with the same HP Maximum you could use `data.data.attributes.hp.max`