## Plugin Control
The tool window seen on the left side of the IDE (in the picture below) is the Astra Explorer Tool Window. We will call this the Explorer View because it allows you to view and explore DB's, their keyspaces, and the tables/collections in them.
[[images/load_data_b3.png]]

Below all of the parts of the Explorer View are labeled. A description of those labels follows:

1. Profile selection dropdown
> a) Selectable list of profiles with valid tokens. The default profile will always appear first.

> b) Selection for editing the config file.

> c) Selection for reloading (reparsing) the Astra Config File. 
NOTE: This file is outside the IDE, and does not auto-save. Any desired changes must be saved prior to reloading

2. Selection for reloading the Astra Explorer View
> This reloads the Databases and associated listings in the view.
NOTE: Any open tables or collections are NOT reloaded with this button.

3. IntelliJ default controls for a tool window.
> a) Gear: Settings selector, allows additional control of the tool window.

> b) Dash: Minimize button, hides the Astra Explorer View.

[[images/astra_explorer_arrows.png]]

## Database Operations

