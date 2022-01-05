## Plugin Control
The tool window seen on the left side of the IDE (in the picture below) is the Astra Explorer Tool Window. We will call this the Explorer View because it allows you to view and explore DB's, their keyspaces, and the tables/collections in them. To expand DBs and their keyspaces either click the down arrow, or double click it.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b3.png" style="height: 900px" />

Below all of the parts of the Explorer View are labeled. A description of those labels follows:

1. Profile selection dropdown
> a) Selectable list of profiles with valid tokens. The default profile will always appear first.

> b) Selection for editing the config file.

> c) Selection for reloading (reparsing) the Astra Config File. 
NOTE: This file is outside the IDE, and does not auto-save. Any desired changes must be saved prior to reloading.

2. Refresh button for the Astra Explorer View
> This reloads the Databases and associated listings in the view.
NOTE: Any open tables or collections are NOT reloaded with this button.

3. IntelliJ default controls for a tool window.
> a) Gear: Settings selector, allows additional control of the tool window.

> b) Dash: Minimize button, hides the Astra Explorer View.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/astra_explorer_arrows.png" style="height: 900px" />

## Database Operations
It should be noted that all database operations are asynchronous and may take time to be fulfilled. Thus a created DB may not appear instantly, and a deleted DB will take time to be removed. While DataStax provides markers for indicating the status of a DB, it does not have indicators for the status of entities contained therein. This means that newly created entities may not appear immediately in the Astra Explorer View and it may need to be refreshed multiple times over a period of time until the server (specifically the responding Casandra node) has a live copy of newly created entities.

### Create a Database
Creating a database is accomplished by right clicking on Databases in the Astra Explorer View. Each option in the popup window must be filled in order to successfully create a database. 

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_db_1.png" style="height: 900px" />

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_db_2.png" style="height: 900px" />

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_db_3.png" style="height: 900px" />

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_db_4.png" style="height: 900px" />

### Delete a Database
To delete a database right click it in the Astra Explorer View and select Delete Database. Then select OK to delete the database.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/delete_db_1.png" style="height: 900px" />

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/delete_db_2.png" style="height: 900px" />

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/delete_db_3.png" style="height: 900px" />

NOTE: If a DB shows a status message then users are unable to delete the DB or create a keyspace in it until the status changes to active.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/db_terminating_delete.png" style="height: 900px" />
### Create a Keyspace
Creating a keyspace is accomplished by right clicking on the desired DB in the Astra Explorer View and selecting Create Keyspace. Then type a unique name for the keyspace and click Create.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_keyspace_1.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_keyspace_2.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_keyspace_3.png" style="height: 900px" />

### Delete a Keyspace
As of the writing of this doc, the Delete Keyspace selection does NOT function, and it will throw an error. However, it is on the roadmap and it can be found by right clicking a keyspace in the Astra Explorer View.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/delete_keyspace_error.png" style="height: 900px" />