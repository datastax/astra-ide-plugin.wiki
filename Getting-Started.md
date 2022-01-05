## Installation

### Using IDE built-in plugin system
  Follow the steps below, then select restart.

  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "DataStax Astra DB Explorer"</kbd> >
  <kbd>Install Plugin</kbd>

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/settings_install.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/settings_install_restart.png" style="height: 900px" />
  
### Manually

  Download the [latest release](https://github.com/datastax/astra-ide-plugin/releases) and install it manually using
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>⚙️</kbd> > <kbd>Install Plugin from Disk...</kbd>
  
(Note: Read [[Building the Plugin|Building the Plugin]] for help with building from the source)
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/git_hub_package.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/side_load.png" style="height: 900px" />

### JetBrains Marketplace
The plugin can also be found on the JetBrains Marketplace website by searching DataStax Astra DB Explorer or [clicking this link](https://plugins.jetbrains.com/plugin/17013-datastax-astra-db-explorer).

## Register
Before using the plugin you must create an account by registering on the DataStax website. ([Registration Link](https://astra.datastax.com/register))

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/register.png" style="height: 900px" />

After creating an account you should receive a verification email. Once the account is active (you should see the dashboard as below), you're ready to generate a key in the plugin.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/dashboard.png" style="height: 900px" />

## Login and Generate Token
When the plugin is loaded with no configuration file the plugin will ask the user to get a token. 

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/no_config_b.png" style="height: 900px" />

Clicking the notification link will open a CEF browser window with the Astra DB login page.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/astra_login_b.png" style="height: 900px" />

Once logged in the browser will load the user's dashboard, and close after obtaining the credentials needed for token generation.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/login_loading.png" style="height: 900px" />

A popup will appear alerting the user that continuing will generate an admin level token in the associated DataStax account.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/agree_and_create_token_b.png" style="height: 900px" />

After agreeing the plugin will request DataStax to generate a token and should reload after a short timeout. The plugin will also open the config file so the user can verify a token has been inserted into it.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/generate_timeout_fix.png" style="height: 900px" />

Once loaded the Astra Explorer Tool Window will be populated with the databases available to role for the given token selected in the profiles list. If the the explorer window does not auto refresh the user should reload the Astra Config File by clicking the link in the notifications. 

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/plugin_loaded.png" style="height: 900px" />

## Creating Other Tokens
To generate a token for a different role users must navigate to the Organization Settings from the DataStax dashboard. 

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/dashboard_token_gen.png" style="height: 900px" />

Once on this page the user should select the Token Management from the menu on the left.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/org_settings_token_gen.png" style="height: 900px" />

Next the user should select the desired role from the drop-down list, then select the Generate Token button.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/select_role.png" style="height: 900px" />

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/generate_token.png" style="height: 900px" />

Before continuing it is _**highly**_ recommended that users download the token. Once a user has navigated away from this page the token can not be retrieved, and another token must be created.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/new_token.png" style="height: 900px" />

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

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/error_cond_2.png" style="height: 900px" />

3. The config file exist, and it can load, but either the token format is wrong or the token is not valid.
Condition two will result in the error below being displayed. (All profiles with valid tokens will load)

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/error_cond_3.png" style="height: 900px" />

Note the More Info link in the notification. This will create a popup which displays additional information about the invalid tokens. 

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/error_cond_more_info.png" style="height: 900px" />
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

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/config_file.png" style="height: 900px" />