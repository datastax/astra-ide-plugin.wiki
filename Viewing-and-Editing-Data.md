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

1. 

[[images/doc_edit_arrows.png]]

The following pictures show a document being edited and the collection searched. This demonstrates both how to edit a single document, as well as an example where clause search. 
[[images/doc_edit_2.png]]
[[images/doc_edit_3.png]]
[[images/doc_edit_4.png]]
[[images/doc_edit_5.png]]

## Table Viewing
[[images/view_table_1a.png]]
[[images/view_table_2.png]]
[[images/view_table_3.png]]
[[images/view_table_4.png]]
[[images/view_table_5.png]]

See Create Index section to achieve next screenshot.

[[images/view_table_6.png]]


## Table Editing

[[images/edit_table_1.png]]
[[images/edit_table_2.png]]
[[images/edit_table_3.png]]