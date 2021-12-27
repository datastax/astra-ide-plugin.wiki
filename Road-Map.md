This is a list of features with various priorities that can expand the capabilities of the plugin. Although effort was given to foresee the needs of users, items may not be properly prioritized (or even listed). If you use this plugin and desire a feature please leave a note in the [Desired Features](https://github.com/datastax/astra-ide-plugin/wiki/Road-Map/#desired-features) section at the bottom of this page.

## Config File

_High Priority/Features:_
<ul>
 <li>Generate Token
 <ul>
  <li>Create token for any role (lower than the current level authorization)
  <li>Provide field for naming token 
  <ul>
   <li>Read file and check for token of same name. If file has error alert that there might be a similarly named profile
  </ul>
  <li>Insert as a new line at end of the file
  <li>Can use devops api for this after initial token generation? 
 </ul>
</ul>

_Low Priority/Enhancements:_
<ul>
<li>Correct ordering of token profiles in dropdown and More Info error screen
<li>If new token is created ask to set/make this the active token
<li>Possibly put other settings in this file 
<ul>
<li> Most likely these will end up implemented with the JetBrains persistent settings interface
</ul>
</ul>

## DevOps API/Database Level

_High Priority/Features:_
<ul>
 <li>Copy Database ID from right click context menu
 <li>Require full database name (or delete in all caps) to delete a database
</ul>

_Low Priority/Enhancements:_
<ul>
 <li>Flags on selections for DB choice in Create Database popup form
 <li>Copy Database ID from right on toolbar in table/collection view/edit windows.
 <li>Revoke token popup from astra setting or profile dropdown
 <ul>
  <li>Allow revoking a toke that was accidently shared
 </ul>
 <li>Private endpoints?
</ul>


## StarGate Table API/Entity Level

_High Priority/Features:_
<ul>
 <li>Where query builder for searching tables
 <li>Delete keyspace from right click context menu
 <li>Edit a table with rows using composite keys
 <li>Create an index for a column in a table
 <li>Create a table
 <ul>
  <li>Have a window with a growable column builder
  <li>Import a CSV
 </ul>
 <li>Add a row to a table
 <li>Remove a row from a table
 <li>Add a new column to a table
 <li>Delete a column from a table
 <li>Delete a table from a keyspace
</ul>

_Low Priority/Enhancements:_
<ul>
 <li>Save table as a CSV file
 <li>View column types (hover or right click context)
 <li>Ability for user define table view size (rows)
 <ul>
  <li>Save the user defined size number in persistent settings
 </ul>
 <li>Select multiple rows/columns to create a new table from
 <li>Create empty from column definitions in a CSV
</ul>

## StarGate Doc API/Entity Level

_High Priority/Features:_
<ul>
 <li>Where query builder for searching collections
 <li>Delete a collection from a keyspace context menu
</ul>

_Low Priority/Enhancements:_
<ul>
 <li>Ability for user define collection browse size (docs)
 <li>Save documents/collections as JSON
 <ul>
  <li>Button on toolbar when browsing
 </ul>
 <li>Insert document from right click context on a collection
 <ul>
  <li>Opens a blank json editor with three lines: open bracket, newline, closed bracket on a new line
 </ul>
 <li>Remove/Delete document button, (near the edit document button)
 <li>Change mouse cursor when hovering over the edit document button/link
 <ul>
  <li>Change text (underline or change color) when hovering
 </ul>
</ul>

## Other Features

<ul>
 <li>Persistent settings to save:
 <ul>
  <li>Add ability to Change config file location
  <li>Most recently used tokens
  <li>Table view/editing settings
  <ul>
   <li>Ability to set color schemes for cells.
   <li>Line, background, etc
   <li>Ability to enable or disable lock icon on read-only cells
  </ul>
  <li>Recent where queries
  <ul>
   <li>They somewhat save but can be lost since not specifically saved to user profile
  </ul>
  <li>Page sizes
  <ul>
   <li>Doc browse page size selection (and custom size)
   <li>Table browse row count selection (and custom size)
  </ul>
 </ul>
 <li>Create cohesive service for tacking available endpoints
 <ul>
  <li>allowing other components to subscribe to this updated listing 
 </ul>
 <li>CQL Console/CLI in a toolwindow
 <li>Other GraphQL integrations
 <li>Detailed information window/popup on DB’s, their costs, and usage stats
</ul>

## Desired Features
1. My most desired feature is a more complete token generation process.
-mforrest20

2. 