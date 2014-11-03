**Questions to consider to define the problem with improving vocabulary search in the catalog**

# Introduction

Currently there are several search mechanisms built into the US IOOS Catalog that take advantage of underlying metadata records of bounding boxes, service type (DAP, WCS, etc), or the dataset type (point, grid, timeseries, trajectory, etc).   For example, the US IOOS Catalog Map (http://catalog.ioos.us/map) allows the user to visually see all the bounding boxes of the available datasets and then select one to drill down and view some or all of its metadata to learn more about it.

One step in building on this search capability would be able to provide a similar search capability for variable name.   For now, the user of US IOOS Catalog has to rely on the title and short description to provide enough context about what types of variables are in the dataset.   

# Questions

What are the underlying metadata records available to catalog.ioos.us that can be searched for?

* The underlying metadata records harvested by the Catalog are in the NGDC Geoportal populated from these production [WAFs](http://www.ngdc.noaa.gov/metadata/published/NOAA/IOOS/).  If you drill down you get to the [list of metadata files](http://www.ngdc.noaa.gov/metadata/published/NOAA/IOOS/SECOORA/iso/).  

What is translated to ESRI metadata records from netCDF/THREDDS/ncML/SOS/?? Other format? 
Questions for consideration to help define the issues to enhancing the search capabilities of the catalog.   

* The Registry transforms the registered metadata records into ISO. 

Example of an ISO Metadata record harvested from SECOORA's SOS service
* [SECOORA ISO record](http://www.ngdc.noaa.gov/metadata/published/NOAA/IOOS/SECOORA/iso_u/xml/neptune.baruch.sc.edu_cgi-bin_ioos_sos.cgi.xml)

Use cases paint a picture of how it might look for user (wouldn't it be nice if -- wibni).  What are the use-cases?
* Some use cases have already been described [here](https://github.com/ioos/catalog/wiki/Use-Cases-for-Vocabulary-Search-Capability).  
* Other use cases could develop from talking with Regional DAC managers. 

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

 