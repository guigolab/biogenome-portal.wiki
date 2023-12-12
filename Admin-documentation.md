The application contains a Content Management System (CMS) section to perform CRUD operations via UI:

## Spreadsheet import

Local samples metadata can be imported from a spreadsheet. The only fields required are the unique identifier of the row and the NCBI taxonomic identifier. The other fields will be stored as metadata. The import function will look for a latitude and longitude field containing the decimal coordinates of where the sample has been collected.

## INSDC related data import

BioSamples, Reads and Assemblies can be directly imported via their respective accession number.

## Organism Creation/Editing

Organism can be created by providing a valid NCBI taxonomic identifier. Many informations can be added to a species via form, such as:
* vernacular names
* link to photos
* custom attributes
* pubblications
* target_list_status
* goat_sequencing_status

## GoaT Upload

A GoaT compliant report file can be uploaded

## Annotation Upload

Annotations can be linked to chromosome level assemblies.

## CRUD tables

The admin area contain the Create-Read-Update-Delete tables of all the models contained in the Database.

