![](https://github.com/a-thousand-channels/a1000c-assets/blob/ecdbda3654c4317364bcaa82507ffffebd0265a8/wiki/Titelbilder/bannerEN/4.importdata.png)

# Import data with CSV ⛓️
This function can be used to import structured data that describes individual locations and is available in CSV format [https://en.wikipedia.org/wiki/CSV_(file format)](https://en.wikipedia.org/wiki/Comma-separated_values).

The import function for our backend can be used both for importing new data and for updating existing data.

❗️CSV can be used if you have organized data with a spreadsheet, for example with LibreOffice, MS Office or Apple Numbers. These programs offer a more or less convenient export function in the CSV file format.


This data can be imported for a specific map layer or for an entire map. As each location in the map must be assigned to a layer, it makes sense to specify a suitable layer as a separate column in the CSV file, for example by specifying the ID (“1”) or the slug (“layername”) of the layer.


![](https://github.com/a-thousand-channels/a1000c-assets/blob/1fac48f52e12ce53e8cc2fe5e58e23a71d3fe648/wiki/import/import%20button%20map%20%26%20layer%20.jpg)

❗️Otherwise the importer will ask you to which layer all locations in the file should be assigned. For this reason, at least one layer must already be created in the map before you start importing your data.

❗️ The table must contain the following minimum information for each entry: Title of the entry (“title”), geocoordinates with longitude (‘lat’) and latitude (“lon”), each as a separate field.

❗️ The columns must each have a header line (a label or header).

❗️ The format of the CSV file must be UTF-8 and can have comma, semicolon or tab as separators.


<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/7b188fcc0c3f135eaa9accd9a3a27bb7298eea0f/wiki/import/import%20menu.png" alt="import menu.png" width="75%" height="auto">

The import function offers the following features:

## Mapping between the header rows of the table and the data fields 

Mapping makes it possible to manually assign individual columns in the CSV file to the fields of the database structure (“Model properties”). This allows the fields to be selected and labeled that are to be imported, even if the labeling of the columns differs from the naming in the database structure. Other columns may not be relevant for the import or there may be no suitable data fields for them. The mapping makes it possible to use different tables for the import that were not created exactly for this structure.

## Adjust (“parse”) values for the import

Automatic data adjustments (“parser”) can also be assigned to a field in the mapping. For example, if the date format needs to be adjusted so that it corresponds to the format in the database. For example, if the date in the table is stored in the European format 1.12.2025 (“dd.mm.yyyy”), the date must be converted to the internal storage format. The same applies to the us format 12/1/2025 (“mm/dd/yyyy”). If the geocoordinates of a location are defined in a column (“Lat, Lon”), their components can be split into two values (‘Lat’ and “Lon”). 
It is also possible to automatically remove the hash character (“#”) in tags so that tags are saved in the database without a hash.

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/7b188fcc0c3f135eaa9accd9a3a27bb7298eea0f/wiki/import/import%20available%20parsers.png" alt="import available parsers.png" width="75%" height="auto">

## Save a mapping
A mapping can be saved under a suitable name and reused for repeated imports.

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/7b188fcc0c3f135eaa9accd9a3a27bb7298eea0f/wiki/import/import%20mapping%20column%20names.png" alt="import mapping column names.png" width="75%" height="auto">

## Duplicate control
In the mapping, certain fields can be defined as key fields (“key”) to prevent existing entries from being overwritten.


<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/7b188fcc0c3f135eaa9accd9a3a27bb7298eea0f/wiki/import/invalid%20entries.png" alt="import entries.png" width="75%" height="auto">

## Validity check
The validity of the data or its importability is checked in all steps of the import. A warning is issued for entries that already exist in the database. However, these entries can also be overwritten or updated by activating the “Overwrite” option.


<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/7b188fcc0c3f135eaa9accd9a3a27bb7298eea0f/wiki/import/import%20mapping%20succsesful.png" alt="import mapping successful.png" width="75%" height="auto">


## ...what does not work
With the import function, it is currently not possible to import multiple images or audio files and their assignment to locations. It is also not possible to import annotations or relations. If you miss these functions, please let us know and we will consider together what can be done. 

Perhaps you have the capacity to build these features yourself, to participate in their development or to sponsor them? [Get in touch with us](https://www.a-thousand-channels.xyz/en#contact-)

