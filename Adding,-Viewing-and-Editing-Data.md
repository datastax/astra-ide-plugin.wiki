## Adding Sample JSON Data
To add JSON data into a DB you must first create a collection for inserting documents into. In the Astra Explorer right click a keyspace in a DB and select Create Collection, then name the collection and click Create. A notification will let you know if the operation was successful.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b1.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b2.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b3.png" style="height: 900px" />

Next create a scratch file and select JSON. Then select the DB, Keyspace, and collection you created in the previous step. NOTE: The JSON data must be formatted as an array of JSON objects to be inserted into the collection.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b4.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b5.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b6.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b7.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b8.png" style="height: 900px" /> 

Copy and paste the data from the Sample JSON Data file below (note the format), select Insert Documents in the toolbar, and wait for the confirmation notification. 
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b9.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b10.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b11.png" style="height: 900px" />

Finally, select your collection from the Astra Explorer. If you do not see your collection listed select refresh to reload the list. (See Astra Explorer Controller)
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b12.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_b13.png" style="height: 900px" />

## Document Browsing
To browse a document collection either double click on the collection, or right click it and select Browse Collection in the Astra Explorer. The collection will open in a new window with a toolbar for browsing through the documents.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_browse_1.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_browse_2.png" style="height: 900px" />

Below all of the parts of the Browse Collection (And View Table) window are labeled. A description of those labels follows:

1. Entity Breadcrumb: Shows what is being viewed in the window
> a) Database
> b) Keyspace
> c) Collection (or Table)
2. Window Tab
> Anytime the same collection or table is opened it will reopen in the same window/tab. This keeps multiple (and possibly outdated) copies from being opened in the same IDE window.
3. Where Clause Field
> Allows for filtering documents/rows when browsing collections/tables. See the [Doc REST API](https://docs.datastax.com/en/astra/docs/read-documents.html) and the following pictures for help using this field. To add a search paramater type it into the field and press Return (Enter). Clearing this field will re-search the Collection/Table with no where clause.
4. Previous Page Button
> Returns to the previous page.
5. Page Indicator
> Shows the current page.
6. Next Page Button
> Progresses to the next page of documents/rows.
7. Page Size Dropdown
> Allows setting the number of documents/rows when browsing collections/tables.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_browse_arrows.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_browse_4.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_browse_5.png" style="height: 900px" />

## Document Editing
To edit a document, click the edit button on the first line of the desired document. (The button appear three times in the picture below on rows 2, 15, and 28) Note: Although the pointer will not change from the text cursor it will open the document in the Document Editor window. 

Like other entities, a document can only be open once per IDE window. Thus, if the document is reopened (while already open) the IDE will focus that window, however the most recent version of the document will not be loaded. If the most recent version of the document is desired, select the refresh button.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_edit_1.png" style="height: 900px" />

Below all of the parts of the Edit Document window are labeled. A description of those labels follows:

1. Entity Breadcrumb: Shows what is being viewed in the window
> a) Database
> b) Keyspace
> c) Collection
> d) Document
> The document currently being edited. Hovering over this field will display the full document name.
2. Update Remote Doc Button
> Pushes the current changes on the document to the cloud. This button is greyed out if the plugin detects there are no changes to the document.
3. Refresh Document Button
> Fetches the document from the cloud and overwrites the edit window with those contents.
4. Edit Document Tab
> Unique tab for editing this document. Can only be opened once per IDE window.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_edit_arrows.png" style="height: 900px" />

The following pictures show a document being edited and the collection searched. This demonstrates both how to edit a single document, as well as an example where clause search. 
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_edit_2.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_edit_3.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_edit_4.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/doc_edit_5.png" style="height: 900px" />

## Adding Sample Table Data
As of the current writing of this wiki doc, there is not currently a way to load **table** data into a DB via the plugin. However adding data through the DataStax Astra dashboard is simple enough. The first step is to create a DB, if you do not have one:

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_a1.png" style="height: 900px" />

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_a2.png" style="height: 900px" />

Then select the DB you you would like to use, and select Load Data in the upper right of the dashboard.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_a3.png" style="height: 900px" />

You can drop a CSV in the upload area or use mock table data provided by DataStax, we will do the second:
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_a4.png" style="height: 900px" />

If you want to use a different name for the table do it here, then scroll down to the bottom.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_a5.png" style="height: 900px" />

At the bottom of the page you will type and select an index. As of writing this doc the plugin does not support editing tables with composite keys, so only select one partition key and no clustering columns if you'd like to edit this data later.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_a6.png" style="height: 900px" />
Select the keyspace to put the data in.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_a7.png" style="height: 900px" />
Return to the IDE and open the table by double clicking on the appropriate table in the plugin explorer. (NOTE: As of the writing of this Doc right clicking and opening the menu will lock the IDE)

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/load_data_a8.png" style="height: 900px" />

## Adding an Index
To add an index first open the DataStax Astra dashboard, then select the desired DB and selected Connect from the tabs in the main view.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_index_1.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_index_2.png" style="height: 900px" />

Scroll down and browse to the link under the Launching Swagger UI section.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_index_3.png" style="height: 900px" />
Once on the swagger API page find the Add Index entry.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_index_4.png" style="height: 900px" />
Select 'Try it out' and enter your current auth token, the keyspace and table name in the corresponding fields. Then type name of the column you would like to be indexed and add a name for the index in JSON format as seen below. Finally press Execute and confirm a "success": true response.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_index_5.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_index_6.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_index_7.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/create_index_8.png" style="height: 900px" />

## Table Viewing
Viewing a table is similar to browsing a collection. Additionally all the toolbar buttons/fields are the same. For help with this toolbar see the above section for the collection toolbar.

NOTE: As of writing this doc, opening a table from the right click context menu will lock the IDE. However, like collections, tables can also be opened by double clicking them. 

Another difference is that tables need specific queries or the addition of an index to properly filter with a where clause query. [Click this link](https://github.com/datastax/astra-ide-plugin/wiki/Getting-Started#adding-an-index-to-the-sample-table) for the section on that topic.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/view_table_1a.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/view_table_2.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/view_table_3.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/view_table_4.png" style="height: 900px" />

The error given with no index and an unrestricted query.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/view_table_5.png" style="height: 900px" />

After adding an index.

<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/view_table_6.png" style="height: 900px" />

## Table Editing
Editing a table can be done anytime a table is being browsed. 
1. Click the cell.
2. Type in a new value.
3a. Press enter to apply the new value.
3b. Press escape to exit editing and return to the old value.

If you are unsure the value changed either change pages, or close and reopen the table to get the latest values.
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/edit_table_1.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/edit_table_2.png" style="height: 900px" />
<img src="https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/images/edit_table_3.png" style="height: 900px" />

## Mock JSON Data
[Link to mock data](https://raw.githubusercontent.com/wiki/datastax/astra-ide-plugin/mock_data.json)