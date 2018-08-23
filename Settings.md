# Settings

These are the settings which are found in GameData/CraftManager/PluginData/settings.cfg.  
If you remove a setting from the .cfg file, it will be replaced with the default value.

* **show_initial_setup_dialog**  
  [**True**/False] - defines whether to show a dialog on the main menu page that asks if KerbalX integration should be enabled.

* **KerbalX_integration_enabled**  
  [True/**False**] - set to True to enables features which require interaction with KerbalX.com (craft sharing, mod lookup etc)

* **ask_to_populate_new_save**  
  [**True**/False] - If this is true, when entering the SPH/VAB in a new save (ie no user made craft present in save), CraftManager will ask if you want to fetch your previous craft from KerbalX (only applies if KerbalX integration is enabled.

* **replace_editor_load_button**  
  [**True**/False] - If true the stock open button in the editors will open Craft Manager instead of the stock craft list.
* **use_stock_toolbar**  
  [**True**/False] - If true the CraftManager icon will appear on the stock toolbar in the editors

* **use_editor_key_shortcuts**  
  [**True**/False] - If true then keyboard shortcuts for save (ctrl+s), new (ctrl+n) and open (ctrl+o) will be available in the editors.

* **screenshot_dir**  
  [string, default: '<ksp_install>/Screenshots'] - The path to a folder where CraftManager will load pictures from when presenting pictures to assign to a craft being uploaded to KerbalX and where pictures taken using CraftManager will be saved.  If the folder is inside the KSP install use '<ksp_install>/dir_name' otherwise use an absolute path (you can use either Linux or Windows separators).

* **show_craft_icon_in_details**  
  [True/**False**] - sets whether to display the craft thumbnail in the right hand 'craft details' panel.
* **show_quick_tag_on_toolbar**  
  [**True**/False] - If true an icon for the quick tag window will be shown on the stock toolbar (QuickTag dialog can also be opened with ctrl+T).

* **main_ui_height_scale**  
  [float, default: 0.8] - adjusts the height of the main UI.

* **clear_save_state_delay**  
  [integer, default: 500] - sets a delay in ms before clearing the save state after loading a craft.  Only adjust (increase) this if you are seeing "this craft has unsaved changes" when loading another craft (and you know the current craft is saved).

* **compact_mode**  
  [True/**False**] - If true the UI will display in Compact Mode
* **exclude_stock_craft**  
  [True/**False**] - set to true to hide the default craft that come with KSP from your craft list.
* **craft_sort_reverse**  
  [True/**False**] - sets if the sort on the craft list is ascending or descending.
* **craft_sort**  
  [string, default: 'name'] - sets which attribute the craft list is sorted by. Can be one of "name", "cost", "crew_capacity", "mass", "part_count", "stage_count", "date_created", "date_updated".

* **sort_tags_by**  
  [string, default: 'name'] - sets which attribute the tags are sorted by. Can be either "name" or "craft_count".

* **tag_filter_mode**  
  [string, default: 'AND'] - sets the mode that tags filter by. Can be "AND" or "OR". AND means that selecting 2 or more tags will only show craft which are in all of the selected tags. OR means that selecting 2 or more tags will show craft that are in any of the selected tags.

* **tag_states**  
  [string, default: ''] - Don't modify manually! defines which tags are currently active.
* **quick_tag_pos**  
  [string, default: 'auto'] - defines where the quick tag UI is shown.