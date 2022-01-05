## How do I get started?

To get started follow the steps in the [Getting Started page here](https://github.com/datastax/astra-ide-plugin/wiki/Getting-Started). To use the plugin you will need:
1. A JetBrains IDE
2. The latest Plugin downloaded from the [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/17013-datastax-astra-db-explorer)
3. An active DataStax account
4. A token, (Or follow the guide mentioned above)
5. Data to view and play with. (See [Adding JSON Data](https://github.com/datastax/astra-ide-plugin/wiki/Adding%2C-Viewing-and-Editing-Data#adding-sample-json-data) and [Adding Table Data](https://github.com/datastax/astra-ide-plugin/wiki/Adding,-Viewing-and-Editing-Data#adding-sample-table-data)) )

## How do I perform CRUD operations on data?
To read about Database/Keyspace CRUD see the [Database Operations](https://github.com/datastax/astra-ide-plugin/wiki/Astra-Explorer-View) subsection of Astra Explorer View

To read about Document/Table CRUD see the appropriate subsections in the [Viewing and Editing Data](https://github.com/datastax/astra-ide-plugin/wiki/Viewing-and-Editing-Data) section.

## What does this error message mean?
It would be hard to write an outline for every error, however generally they have been written to explain themselves. Most errors occur when there is some failure to interact with a DataStax server. In these cases there will often be a 'More Info' button that provides more details on the HTTP error that occurred and should give insight into what went wrong. To see an example of this button view the [Astra Config File Errors](https://github.com/datastax/astra-ide-plugin/wiki/Getting-Started#errors) subsection of the Getting Started page

## Why can't I do every/all operations?
Unfortunately not every operation possible with the Astra REST API is possible with the plugin. In the future it should be possible to implement every operation from the API within the plugin's GUI. To view an outline of these features please see the [Road Map section.](https://github.com/datastax/astra-ide-plugin/wiki/Road-Map)