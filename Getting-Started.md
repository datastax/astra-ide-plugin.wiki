## Register
Before using the plugin you must create an account by registering on the DataStax website. ([Registration Link](https://astra.datastax.com/register))

[[images/register.png]]

After creating an account you should receive a verification email. Once the account is active (you should see the dashboard as below), you're ready to generate a key in the plugin.

[[images/dashboard.png]]

## Login and Generate Token
When the plugin is loaded with no configuration file the plugin will ask the user to get a token. 

[[images/no_config.png]]

Clicking the notification link will open a CEF browser window with the Astra DB login page.

[[images/astra_login.png]]

Once logged in the browser will load the user's dashboard, and close after obtaining the credentials needed for token generation.

[[images/login_loading.png]]

A popup will appear alerting the user that continuing will generate an admin level token in the associated DataStax account.

[[images/agree_and_create_token.png]]

After agreeing the plugin request DataStax to generate a token and should reload after a short timeout. The plugin will also open the config file so the user can verify a token has been inserted into it.

[[images/generate_timeout_fix.png]]

Once loaded the Astra Explorer Tool Window will be populated with the databases available to role for the given token selected in the profiles list. If the the explorer window does not auto refresh the user should reload the profiles config by clicking the link in the notifications. 

[[images/plugin_loaded.png]]
## Creating Other Tokens
## Astra Config File
## Adding Sample Data