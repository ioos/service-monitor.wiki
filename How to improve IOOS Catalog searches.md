I. High Level 

Use cases (wouldn't it be nice if)
https://github.com/ioos/catalog/wiki/Use-Cases-for-Vocabulary-Search-Capability 

II. Under the hood

How variable names translated into keywords metadata field
One example THREDDS (netCDF) --> ncISO
Variable names are added to the keyword ISO metadata field
http://wiki.esipfed.org/index.php/Attribute_Convention_for_Data_Discovery_%28ACDD%29

Need more technical detail here from _________? IOOS/ASA or RAs or NGDC?

III. key-word search on ISO metadata in registry by IOOS Catalog
       1. Geoportal keyword Search Example (REST API)
       2. NGDC CSW Service Endpoint XML POST Example
       3. Using python oswlib.csw keyword search

IV. Examples of what variables translated and exposed by IOOS Catalog
How will these be searched if you don’t know what it is called or how it is spelled?

V. Beyond keyword search using other metadata records to understand context for search

ISO-19115-2
/gmi:MI_Metadata
/gmd:identificationInfo
/gmd:MD_DataIdentification
/gmd:descriptiveKeywords
/gmd:MD_Keywords
/gmd:keyword
/gco:CharacterString

VI. Concept and Topic Search Tools available

1. Available ERSI search capabilities
a. Lucene Search Text Queries
b. Enable one ontology
 
2. Outside Vocabulary/Ontology Services
a. Vocabularies on MMI-ORR
b. SPARQL Endpoint

VII.  How to provide semantic search capability in IOOS Catalog?
What’s the next step? More vocab mappings?  One ontology to rule them all?

 