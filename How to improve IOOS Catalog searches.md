

# Introduction

Searching for datasets in a catalog are based on knowing the Who, What, When and Where-- the 4 W's.    Currently there are several search mechanisms built into the US IOOS Catalog that take advantage of underlying metadata records to find datasets based on which regional associations (Who) and geographic location bounding (Where).  For example, the [US IOOS Catalog Map](http://catalog.ioos.us/map) allows the user to visually see all the bounding boxes of the available datasets for the AOOS Region and then select one to drill down and view some or all of its metadata to learn more about it.  

To provide search for the What of the datasets, we need a capability to search what variables are available in the datasets and what the dataset is about in context.  Currently, to find datasets with specific variables, the user of US IOOS Catalog has to rely on the title and short description to provide enough context about what types of variables are in the dataset or visit each dataset to get its list of variable names.  

One step in building on this search capability would be to provide a similar search capability for variable name.   For example, based on the available variable names, only show on the geographic map, the datasets containing the specific parameter the user is after.  This may seem simple enough, but when presented with the a number of issues discussed below, there will be limitations on how this will work given the current translations and abilities of the endpoints and how people search.  The following documentation outlines these issues and will conclude with some options for building in the capability to search for the What in the US IOOS Catalog.

# Questions

Questions for consideration to help define the issues to enhancing the search capabilities of the catalog. 

*What are the underlying metadata records available to catalog.ioos.us that can be used to search context and variables names?
*What is translated to ESRI metadata records from netCDF/THREDDS/ncML/SOS/?? Other format? 
*What is provided by OGC-CSW endpoint to the Catalog and does it further limit searching 

-------------------

* The Registry transforms the registered metadata records into ISO. 

Example of an ISO Metadata record harvested from SECOORA's SOS service
* [SECOORA ISO record](http://www.ngdc.noaa.gov/metadata/published/NOAA/IOOS/SECOORA/iso_u/xml/neptune.baruch.sc.edu_cgi-bin_ioos_sos.cgi.xml)

Use cases paint a picture of how it might look for user (wouldn't it be nice if -- wibni).  What are the use-cases?
* Some use cases have already been described [here](https://github.com/ioos/catalog/wiki/Use-Cases-for-Vocabulary-Search-Capability).  
* Other use cases could develop from talking with Regional DAC managers. 

------------------

I. High Level 

Use cases (wouldn't it be nice if)
https://github.com/ioos/catalog/wiki/Use-Cases-for-Vocabulary-Search-Capability 

II. Under the hood

How variable names translated into keywords metadata field

* The underlying metadata records harvested by the Catalog are in the NGDC Geoportal populated from these production [WAFs](http://www.ngdc.noaa.gov/metadata/published/NOAA/IOOS/).  If you drill down you get to the [list of metadata files](http://www.ngdc.noaa.gov/metadata/published/NOAA/IOOS/SECOORA/iso/).  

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

 