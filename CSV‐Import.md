# Import Columns
The following columns can be imported:

## ARK
Can contain a valid ARK (example value: ark:9999/b1c2d3f4g5) or can be empty. If the ARK already exists in AMS, then the value is used to determine the right record to update the remaining fields. If the ARK does not exist, it will be imported, if the containing NAAN has been registerd in AMS. If the ARK field is empty and the URI field contains a value, a new ARK will be minted during import.

## URI
Can contain a valid URI (example: https://www.burgerbib.ch) or can be empty. If the ARK field is empty, while the URI field has an value, a new ARK will be generated during the import. If the ARK and the URI field are both empty, the import of the row will fail.

## Metadata
Metadata in the [Electronic Resource Citation (ERC)](https://www.dublincore.org/groups/kernel/spec/) format.

## HTTP Status Code
An HTTP status code that is recorded in the system under HTTP status codes (example value: 410).