# Import Columns
A CSV with the following columns can be imported:

## ARK
Can contain a valid ARK (e.g., `ark:9999/b1c2d3f4g5`) or can be empty. 
* If the ARK already exists in AMS, then the value is used to determine the right record to update the remaining fields. 
* If the ARK does not exist, it will be imported if the containing NAAN has been registered in AMS. 
* If the ARK field is empty and the URI field contains a value, a new ARK will be minted during import.

## URI
Can contain a valid URI (e.g., `https://www.burgerbib.ch`) or can be empty. 
* If the ARK field is empty, while the URI field has an value, a new ARK will be generated during the import. 
* If the ARK and the URI field are both empty, the import of the row will fail.

## Metadata
Metadata in the [Electronic Resource Citation (ERC)](https://www.dublincore.org/groups/kernel/spec/) format (e.g., `erc:\r\nnote: hello world!\r\n\r\n`).

## HTTP Status Code
An [HTTP status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) that is recorded in the system under HTTP status codes (e.g., `410`).

# Metadata merge strategy
Choose a “Metadata merge strategy” to determine how the data from the metadata column will be imported. In the following chapters you find a short description of the different strategies.

## Keep
Everything is kept. New values are added to the existing ones.

Existing metadata:
```
erc: 
who: Burgerbibliothek Bern
what: Test
```

Metadata to import:
```
erc: 
what: Example
note: Hello World!
```

Merged metadata using keep strategy:
```
erc: 
who: Burgerbibliothek Bern
what: Test; Example
note: Hello World!
```

## Overwrite
Existing values get overwritten, and new values are added.

Existing metadata:
```
erc: 
who: Burgerbibliothek Bern
what: Test
```

Metadata to import:
```
erc: 
what: Example
note: Hello World!
```

Merged metadata using overwrite strategy:
```
erc: 
who: Burgerbibliothek Bern
what: Example
note: Hello World!
```

## Substitute
Existing metadata:
```
erc: 
who: Burgerbibliothek Bern
what: Test
```

Metadata to import:
```
erc: 
what: Example
note: Hello World!
```

Merged metadata using substitute strategy:
```
erc: 
what: Example
note: Hello World!
```

## Option “Skip entries with existing URIs”
If this option is selected and the ARK field is empty, the import row will be skipped if the URI is already existent in a record.