## Document Browsing
To browse a document collection either double click on the collection, or right click it and select Browse Collection in the Astra Explorer. The collection will open in a new window with a toolbar for browsing through the documents.

[[images/doc_browse_1.png]]
[[images/doc_browse_2.png]]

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

[[images/doc_browse_arrows.png]]
[[images/doc_browse_4.png]]
[[images/doc_browse_5.png]]

## Document Editing
To edit a document, click the edit button on the first line of the desired document. (The button appear three times in the picture below on rows 2, 15, and 28)

Note: Although the pointer will not change from the text cursor it will open the document in the Document Editor window. Like other entities, a document can only be open once per IDE window. Thus, if the document is reopened (while already open) the IDE will focus that window, however the most recent version of the document will not be loaded. If the most recent version of the document is desired, select the refresh button.
[[images/doc_edit_1.png]]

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
[[images/doc_edit_arrows.png]]

The following pictures show a document being edited and the collection searched. This demonstrates both how to edit a single document, as well as an example where clause search. 
[[images/doc_edit_2.png]]
[[images/doc_edit_3.png]]
[[images/doc_edit_4.png]]
[[images/doc_edit_5.png]]

## Table Viewing
Viewing a table is similar to browsing a collection. Additionally all the toolbar buttons/fields are the same. For help with this toolbar see the above section for the collection toolbar.

NOTE: As of writing this doc, opening a table from the right click context menu will lock the IDE. However, like collections, tables can also be opened by double clicking them. 

Another difference is that tables need specific queries or the addition of an index to properly filter with a where clause query. [Click this link](https://github.com/datastax/astra-ide-plugin/wiki/Getting-Started#adding-an-index-to-the-sample-table) for the section on that topic.
[[images/view_table_1a.png]]
[[images/view_table_2.png]]
[[images/view_table_3.png]]
[[images/view_table_4.png]]

The error given with no index and an unrestricted query.

[[images/view_table_5.png]]

After adding an index.

[[images/view_table_6.png]]

## Table Editing
Editing a table can be done anytime a table is being browsed. 
1. Click the cell.
2. Type in a new value.
3a. Press enter to apply the new value.
3b. Press escape to exit editing and return to the old value.

If you are unsure the value changed either change pages, or close and reopen the table to get the latest values.
[[images/edit_table_1.png]]
[[images/edit_table_2.png]]
[[images/edit_table_3.png]]