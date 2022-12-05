# 1. Request the latest publication list

Every month you have to send the following email to Luise to get the latest publication's reference information:

> "Would you be so kind as to send me the latest publications in a document with RIS format? The latest document you sent me had the date DD.MM.YYYY in its name"

The date corresponds to that of the latest RIS document sent by Luise. She always adds the date to the files she sends.

# 2. Add the new publications to the main Excel

1.	Import file to Zotero:
> Open Zotero->File->Import->select the RIS document

2.	Export the created folder with the new entries as CSV:
> Right-click on the imported folder-> export collection-> CSV

3.	Open in Excel:
> For this step, we have to specify that the fields are separated by a comma. I personally do it by opening the CSV file with Libre Office, specifying the separation there (a window appears right when you open it), and then saving it as an excel file.

4.	Open the excel file with the new entries and paste them into the file with the old entries (_iDiv Publications with data and code information up to 21.11.2022 (full list with Zotero format).xlsx_).

# 3. Erase duplicated values from the publication list.

When you add the new data to excel, usually there are some duplicated values because Louise sends the publication with an “overlap buffer” to avoid missing any publications. Also, when importing to or exporting from Zotero, sometimes duplicates are created. To find and erase these duplicates, follow the next procedure:

## Identify the duplicates by highlighting them with another color:

1.	Select the column that could show you the duplicates better (author, title, or doi).

2.	Home-> Styles-> Conditional formatting-> Highlight Cell Rules-> Duplicate values.

3.	All rows that have a duplicated value will appear highlighted in red. To have a better look, you can apply the “ascending” or “descending” filter on the column you used as a reference. There you will see the duplicated publications one after the other.

## Erase only the duplicated publications that don’t have the data and code information yet

1.	Make sure the highlighted column is filtered in alphabetic order. This way, we make sure that in the next step, there won’t be hidden rows between the rows we will be erasing. When erasing, any hidden rows will also be erased, and we would lose information.

2.	In the highlighted column, filter by color and choose the color red, representing the duplicated values. Now, if you check the columns with code and data information, you will see that for each duplicate, one is filled out, and one is not.

3.	 Select one of these data or code columns, apply the “ascending” or “descending” filter, and then filter to only have the blank cell “blank”. These are the duplicated publications that haven’t been rated.

4.	You can select all those rows and erase them. Before erasing, double check, there are no hidden values by looking at the number of the rows; they shouldn’t have any interruptions (the interruptions are the hidden values)

_You will know if you successfully erased all the duplicates if no more cells of the reference column are highlighted in red._

# 4. Add the data and code information to EndNote

If you want to include the entries from the Excel back to EndNote, you have to modify the configuration of EndNote's fields and match the Excel columns to the order and spelling of EndNote's fields. This process is described in more detail in the file "iDiv Publications with data and code information for exporting to EndNote (21.11.2022 as date of the last publication included).xlsx".

I tried to find a way to import the references plus the data and code to Zotero or RabRef, but I couldn't figure it out. The best at the moment is to include the extra information in the custom fields of EndNote. 