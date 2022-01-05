## Installation

### Using IDE built-in plugin system
  Follow the steps below, then select restart.

  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "DataStax Astra DB Explorer"</kbd> >
  <kbd>Install Plugin</kbd>

[[images/settings_install.png]]
[[images/settings_install_restart.png]]
  
### Manually

  Download the [latest release](https://github.com/datastax/astra-ide-plugin/releases) and install it manually using
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>⚙️</kbd> > <kbd>Install Plugin from Disk...</kbd>
  
(Note: Read [[Building the Plugin|Building the Plugin]] for help with building from the source)
[[images/side_load.png]]

### JetBrains Marketplace
The plugin can also be found on the JetBrains Marketplace website by searching DataStax Astra DB Explorer or [clicking this link](https://plugins.jetbrains.com/plugin/17013-datastax-astra-db-explorer).

## Register
Before using the plugin you must create an account by registering on the DataStax website. ([Registration Link](https://astra.datastax.com/register))

[[images/register.png]]

After creating an account you should receive a verification email. Once the account is active (you should see the dashboard as below), you're ready to generate a key in the plugin.

[[images/dashboard.png]]

## Login and Generate Token
When the plugin is loaded with no configuration file the plugin will ask the user to get a token. 

[[images/no_config_b.png]]

Clicking the notification link will open a CEF browser window with the Astra DB login page.

[[images/astra_login_b.png]]

Once logged in the browser will load the user's dashboard, and close after obtaining the credentials needed for token generation.

[[images/login_loading.png]]

A popup will appear alerting the user that continuing will generate an admin level token in the associated DataStax account.

[[images/agree_and_create_token_b.png]]

After agreeing the plugin will request DataStax to generate a token and should reload after a short timeout. The plugin will also open the config file so the user can verify a token has been inserted into it.

[[images/generate_timeout_fix.png]]

Once loaded the Astra Explorer Tool Window will be populated with the databases available to role for the given token selected in the profiles list. If the the explorer window does not auto refresh the user should reload the Astra Config File by clicking the link in the notifications. 

[[images/plugin_loaded.png]]
## Creating Other Tokens
To generate a token for a different role users must navigate to the Organization Settings from the DataStax dashboard. 

[[images/dashboard_token_gen.png]]

Once on this page the user should select the Token Management from the menu on the left.

[[images/org_settings_token_gen.png]]

Next the user should select the desired role from the drop-down list, then select the Generate Token button.

[[images/select_role.png]]

[[images/generate_token.png]]

Before continuing it is _**highly**_ recommended that users download the token. Once a user has navigated away from this page the token can not be retrieved, and another token must be created.

[[images/new_token.png]]

To use the new token in the DataStax plugin users should copy and paste the token field value into the Astra Config File, **save the file**, then select Reload Profiles in the Astra Explorer. Not saving the file will result in loading the previous version in storage. For more help with this please see the Astra Config File section and Plugin Control section of the Astra Explorer topic.

## Astra Config File
Profiles for the plugin are stored in the Astra Config File, which is a TOML file. The plugin uses [Konf by uchuhimo](https://github.com/uchuhimo/konf) for parsing the configuration file. The '#' character denotes lines that are commented out and not parsed. 

Most of the config file contains important comments for using DataStax tokens and maintaining account security. The bottom section contains the information that is parsed by the plugin and used for populating the profile dropdown.
### Errors
There are three error conditions for loading the file:
1. No config file exist (as seen in picture one of the Login and Generate Token section above)
2. The config file exist but there is a formatting issue keeping it from being parsed.
> * There are multiple profiles with the same name.
> * There are missing quotations or profile names with spaces.

[[images/error_cond_2.png]]

3. The config file exist, and it can load, but either the token format is wrong or the token is not valid.
Condition two will result in the error below being displayed. (All profiles with valid tokens will load)

[[images/error_cond_3.png]]

Note the More Info link in the notification. This will create a popup which displays additional information about the invalid tokens. 

[[images/error_cond_more_info.png]]
### Formatting Profile Names
Generally there are three (3) rules for profiles in the Astra Config File:
1. Profile names must be unique.
2. Profile names don't need to be quoted, however only quoted names may contain spaces.
3. Token strings must be quoted.

Additionally the following behavior should be noted:
* Underscores in unquoted names are ignored.
* Dashes in quoted/unquoted names remain.
* Multiple profiles can contain the same token.
* Examples of functional profile names can be seen in the picture below.

[[images/config_file.png]]

## Adding Sample Table Data
As of the current writing of this wiki doc, there is not currently a way to load **table** data into a DB via the plugin. However adding data through the DataStax Astra dashboard is simple enough. The first step is to create a DB, if you do not have one:

[[images/load_data_a1.png]]

[[images/load_data_a2.png]]

Then select the DB you you would like to use, and select Load Data in the upper right of the dashboard.

[[images/load_data_a3.png]]

You can drop a CSV in the upload area or use mock table data provided by DataStax, we will do the second:
[[images/load_data_a4.png]]]

If you want to use a different name for the table do it here, then scroll down to the bottom. 
[[images/load_data_a5.png]]

At the bottom of the page you will type and select an index. As of writing this doc the plugin does not support editing tables with composite keys, so only select one partition key and no clustering columns if you'd like to edit this data later.
[[images/load_data_a6.png]]
Select the keyspace to put the data in.
[[images/load_data_a7.png]]
Return to the IDE and open the table by double clicking on the appropriate table in the plugin explorer. (NOTE: As of the writing of this Doc right clicking and opening the w

[[images/load_data_a8.png]]

## Adding Sample JSON Data
To add JSON data into a DB you must first create a collection for inserting documents into. In the Astra Explorer right click a keyspace in a DB and select Create Collection, then name the collection and click Create. A notification will let you know if the operation was successful.
[[images/load_data_b1.png]]
[[images/load_data_b2.png]]
[[images/load_data_b3.png]]

Next create a scratch file and select JSON. Then select the DB, Keyspace, and collection you created in the previous step. NOTE: The JSON data must be formatted as an array of JSON objects to be inserted into the collection.

[[images/load_data_b4.png]]
[[images/load_data_b5.png]]
[[images/load_data_b6.png]]
[[images/load_data_b7.png]]
[[images/load_data_b8.png]]

Copy and paste the data from the Sample JSON Data file below (note the format), select Insert Documents in the toolbar, and wait for the confirmation notification. 
[[images/load_data_b9.png]]
[[images/load_data_b10.png]]
[[images/load_data_b11.png]]

Finally, select your collection from the Astra Explorer. If you do not see your collection listed select refresh to reload the list. (See Astra Explorer Controller)
[[images/load_data_b12.png]]
[[images/load_data_b13.png]]

## Mock JSON Data
[Link to mock data](https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/mock_data.json)

## Adding an index to the sample table
To add an index first open the DataStax Astra dashboard, then select the desired DB and selected Connect from the tabs in the main view.
[[images/create_index_1.png]]
[[images/create_index_2.png]]

Scroll down and browse to the link under the Launching Swagger UI section.
[[images/create_index_3.png]]
Once on the swagger API page find the Add Index entry.
[[images/create_index_4.png]]
Select 'Try it out' and enter your current auth token, the keyspace and table name in the corresponding fields. Then type name of the column you would like to be indexed and add a name for the index in JSON format as seen below. Finally press Execute and confirm a "success": true response.
[[images/create_index_5.png]]
[[images/create_index_6.png]]
[[images/create_index_7.png]]
[[images/create_index_8.png]]