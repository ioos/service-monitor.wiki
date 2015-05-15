# API

### Harvesting Metrics

#### JSON


URL: http://catalog.ioos.us/api/metrics

This endpoint returns a JSON response containing all of the database metric
count records. The return is sorted by date in descending order. The URL
supports pagination using the start and stop parameters. By default the number
of records returned is limited to 100.

Parameters: 
  - start: the starting offset from the start of the records
  - stop: the ending offset from the start of the records

Examples:

```
# Fetch JSON records for 3 records after the first 100
curl -i -XGET 'http://catalog.ioos.us/api/metrics?start=100&stop=103'

HTTP/1.1 200 OK
Server: nginx/1.0.15
Date: Fri, 15 May 2015 14:42:43 GMT
Content-Type: application/json
Connection: keep-alive
Content-Length: 4157

{
    "results": [
        {
            "_id": {
                "$oid": "5541f16c483fc52fccde0a85"
            },
            "count": [
                {
                    "_id": "DAP",
                    "active_count": 2692,
                    "count": 5836,
                    "inactive_count": 3144
                },
                {
                    "_id": "SOS",
                    "active_count": 1342,
                    "count": 3328,
                    "inactive_count": 1986
                },
                {
                    "_id": "WCS",
                    "active_count": 111,
                    "count": 2025,
                    "inactive_count": 1914
                },
                {
                    "_id": "WMS",
                    "active_count": 843,
                    "count": 1239,
                    "inactive_count": 396
                }
            ],
            "date": {
                "$date": 1430385004594
            },
            "stats_type": "services_by_type"
        },
        {
            "_id": {
                "$oid": "5541f16c483fc52fccde0a84"
            },
            "count": [
                {
                    "_id": "HFradar_DAC",
                    "active_count": 78,
                    "count": 78,
                    "inactive_count": 0
                },
                {
                    "_id": "SECOORA",
                    "active_count": 208,
                    "count": 595,
                    "inactive_count": 387
                },
                {
                    "_id": "CDIP",
                    "active_count": 1390,
                    "count": 1404,
                    "inactive_count": 14
                },
                {
                    "_id": "GCOOS",
                    "active_count": 10,
                    "count": 987,
                    "inactive_count": 977
                },
                {
                    "_id": "NERACOOS",
                    "active_count": 1381,
                    "count": 1409,
                    "inactive_count": 28
                },
                {
                    "_id": "Glider_DAC",
                    "active_count": 221,
                    "count": 264,
                    "inactive_count": 43
                },
                {
                    "_id": "PacIOOS",
                    "active_count": 329,
                    "count": 436,
                    "inactive_count": 107
                },
                {
                    "_id": "CARICOOS",
                    "active_count": 26,
                    "count": 3836,
                    "inactive_count": 3810
                },
                {
                    "_id": "Other",
                    "active_count": 1,
                    "count": 1339,
                    "inactive_count": 1338
                },
                {
                    "_id": "AOOS",
                    "active_count": 49,
                    "count": 364,
                    "inactive_count": 315
                },
                {
                    "_id": "GLOS",
                    "active_count": 29,
                    "count": 39,
                    "inactive_count": 10
                },
                {
                    "_id": "MODELING_TESTBED",
                    "active_count": 240,
                    "count": 352,
                    "inactive_count": 112
                },
                {
                    "_id": "NAVY",
                    "active_count": 44,
                    "count": 74,
                    "inactive_count": 30
                },
                {
                    "_id": "SCCOOS",
                    "active_count": 46,
                    "count": 46,
                    "inactive_count": 0
                },
                {
                    "_id": "NOAA-CO-OPS",
                    "active_count": 23,
                    "count": 23,
                    "inactive_count": 0
                },
                {
                    "_id": "MARACOOS",
                    "active_count": 737,
                    "count": 849,
                    "inactive_count": 112
                },
                {
                    "_id": "CeNCOOS",
                    "active_count": 161,
                    "count": 303,
                    "inactive_count": 142
                },
                {
                    "_id": "NANOOS",
                    "active_count": 12,
                    "count": 21,
                    "inactive_count": 9
                },
                {
                    "_id": "NOAA-NDBC",
                    "active_count": 1,
                    "count": 3,
                    "inactive_count": 2
                },
                {
                    "_id": "USGS-CMGP",
                    "active_count": 2,
                    "count": 6,
                    "inactive_count": 4
                }
            ],
            "date": {
                "$date": 1430385004520
            },
            "stats_type": "services_by_ra"
        },
        {
            "_id": {
                "$oid": "5541d63d483fc55dea03da1b"
            },
            "count": [
                {
                    "_id": "HFradar_DAC",
                    "active_services": 26,
                    "inactive_services": 0,
                    "total_services": 26
                },
                {
                    "_id": "SECOORA",
                    "active_services": 95,
                    "inactive_services": 137,
                    "total_services": 232
                },
                {
                    "_id": "CDIP",
                    "active_services": 34,
                    "inactive_services": 666,
                    "total_services": 700
                },
                {
                    "_id": "GCOOS",
                    "active_services": 38,
                    "inactive_services": 769,
                    "total_services": 807
                },
                {
                    "_id": "NERACOOS",
                    "active_services": 750,
                    "inactive_services": 36,
                    "total_services": 786
                },
                {
                    "_id": "Glider_DAC",
                    "active_services": 45,
                    "inactive_services": 165,
                    "total_services": 210
                },
                {
                    "_id": "PacIOOS",
                    "active_services": 135,
                    "inactive_services": 83,
                    "total_services": 218
                },
                {
                    "_id": "CARICOOS",
                    "active_services": 3,
                    "inactive_services": 1166,
                    "total_services": 1169
                },
                {
                    "_id": "Glider_DAC_2",
                    "active_services": 4,
                    "inactive_services": 0,
                    "total_services": 4
                },
                {
                    "_id": "Other",
                    "active_services": 0,
                    "inactive_services": 669,
                    "total_services": 669
                },
                {
                    "_id": "AOOS",
                    "active_services": 93,
                    "inactive_services": 1838,
                    "total_services": 1931
                },
                {
                    "_id": "GLOS",
                    "active_services": 22,
                    "inactive_services": 17,
                    "total_services": 39
                },
                {
                    "_id": "MODELING_TESTBED",
                    "active_services": 118,
                    "inactive_services": 0,
                    "total_services": 118
                },
                {
                    "_id": "NAVY",
                    "active_services": 18,
                    "inactive_services": 3,
                    "total_services": 21
                },
                {
                    "_id": "SCCOOS",
                    "active_services": 46,
                    "inactive_services": 0,
                    "total_services": 46
                },
                {
                    "_id": "NOAA-CO-OPS",
                    "active_services": 984,
                    "inactive_services": 64,
                    "total_services": 1048
                },
                {
                    "_id": "MARACOOS",
                    "active_services": 295,
                    "inactive_services": 185,
                    "total_services": 480
                },
                {
                    "_id": "NANOOS",
                    "active_services": 50,
                    "inactive_services": 15,
                    "total_services": 65
                },
                {
                    "_id": "CeNCOOS",
                    "active_services": 2899,
                    "inactive_services": 2161,
                    "total_services": 5060
                },
                {
                    "_id": "USGS-CMGP",
                    "active_services": 2,
                    "inactive_services": 4,
                    "total_services": 6
                },
                {
                    "_id": "NOAA-NDBC",
                    "active_services": 847,
                    "inactive_services": 76,
                    "total_services": 923
                }
            ],
            "date": {
                "$date": 1430378045440
            },
            "stats_type": "datasets_by_ra"
        }
    ]
}
```


```
# Fetch the first 10 records
curl -i -XGET http://catalog.ioos.us/api/metrics?start=0&stop=10
```

#### CSV

URL: [http://catalog.ioos.us/csv/metrics/services_by_type](http://catalog.ioos.us/csv/metrics/services_by_type)

This endpoint returns a CSV containing the first 100 records of the service metrics. The following are the columns:
 - date (ISO-8601 Datetime string)
 - service\_type
 - active\_count
 - inactive\_count
 - count

Parameters: 
  - start: the starting offset from the start of the records
  - stop: the ending offset from the start of the records

```
# Fetch
curl -i -XGET http://catalog.ioos.us/csv/metrics/services_by_type\?start\=100\&stop\=102

HTTP/1.1 200 OK
Server: nginx/1.0.15
Date: Fri, 15 May 2015 14:41:18 GMT
Content-Type: text/csv
Connection: keep-alive
Content-Length: 423

date,service_type,active_count,inactive_count,count
2015-03-27T07:13:40.010000,DAP,2640,3032,5672
2015-03-27T07:13:40.010000,SOS,1344,1972,3316
2015-03-27T07:13:40.010000,WCS,105,1918,2023
2015-03-27T07:13:40.010000,WMS,785,397,1182
2015-03-26T09:10:05.682000,DAP,2640,3032,5672
2015-03-26T09:10:05.682000,SOS,1344,1972,3316
2015-03-26T09:10:05.682000,WCS,105,1918,2023
2015-03-26T09:10:05.682000,WMS,785,397,1182
```


URL: [http://catalog.ioos.us/csv/metrics/datasets_by_ra](http://catalog.ioos.us/csv/metrics/datasets_by_ra)

This endpoint returns a CSV containing the first 100 records of the service metrics. The following are the columns:
 - date (ISO-8601 Datetime string)
 - service\_type
 - active\_count
 - inactive\_count
 - count

Parameters: 
  - start: the starting offset from the start of the records
  - stop: the ending offset from the start of the records

```
# Fetch
curl -i -XGET http://catalog.ioos.us/csv/metrics/datasets_by_ra\?start\=100\&stop\=102

HTTP/1.1 200 OK
Server: nginx/1.0.15
Date: Fri, 15 May 2015 14:41:18 GMT
Content-Type: text/csv
Connection: keep-alive
Content-Length: 423

date,provider,active_services,inactive_services,total_services
2015-03-27T07:13:41.480000,HFradar_DAC,26,0,26
2015-03-27T07:13:41.480000,SECOORA,95,137,232
2015-03-27T07:13:41.480000,CDIP,30,666,696
2015-03-27T07:13:41.480000,GCOOS,37,769,806
2015-03-27T07:13:41.480000,NERACOOS,727,4,731
2015-03-27T07:13:41.480000,Glider_DAC,45,155,200
2015-03-27T07:13:41.480000,PacIOOS,135,83,218
2015-03-27T07:13:41.480000,CARICOOS,1,1166,1167
2015-03-27T07:13:41.480000,Glider_DAC_2,4,0,4
2015-03-27T07:13:41.480000,Other,0,669,669
2015-03-27T07:13:41.480000,AOOS,93,1788,1881
2015-03-27T07:13:41.480000,GLOS,25,14,39
2015-03-27T07:13:41.480000,MODELING_TESTBED,118,0,118
2015-03-27T07:13:41.480000,NAVY,18,3,21
2015-03-27T07:13:41.480000,SCCOOS,46,0,46
2015-03-27T07:13:41.480000,NOAA-CO-OPS,982,64,1046
2015-03-27T07:13:41.480000,MARACOOS,296,182,478
2015-03-27T07:13:41.480000,NANOOS,50,15,65
2015-03-27T07:13:41.480000,CeNCOOS,2733,2138,4871
2015-03-27T07:13:41.480000,USGS-CMGP,2,4,6
2015-03-27T07:13:41.480000,NOAA-NDBC,842,76,918
2015-03-26T09:10:08.522000,HFradar_DAC,26,0,26
2015-03-26T09:10:08.522000,SECOORA,95,137,232
2015-03-26T09:10:08.522000,CDIP,30,666,696
2015-03-26T09:10:08.522000,GCOOS,37,769,806
2015-03-26T09:10:08.522000,NERACOOS,721,4,725
2015-03-26T09:10:08.522000,Glider_DAC,45,155,200
2015-03-26T09:10:08.522000,PacIOOS,135,83,218
2015-03-26T09:10:08.522000,CARICOOS,1,1166,1167
2015-03-26T09:10:08.522000,Glider_DAC_2,4,0,4
2015-03-26T09:10:08.522000,Other,0,669,669
2015-03-26T09:10:08.522000,AOOS,93,1788,1881
2015-03-26T09:10:08.522000,GLOS,25,14,39
2015-03-26T09:10:08.522000,MODELING_TESTBED,118,0,118
2015-03-26T09:10:08.522000,NAVY,18,3,21
2015-03-26T09:10:08.522000,SCCOOS,46,0,46
2015-03-26T09:10:08.522000,NOAA-CO-OPS,982,64,1046
2015-03-26T09:10:08.522000,MARACOOS,296,182,478
2015-03-26T09:10:08.522000,NANOOS,50,15,65
2015-03-26T09:10:08.522000,CeNCOOS,2733,2138,4871
2015-03-26T09:10:08.522000,USGS-CMGP,2,4,6
2015-03-26T09:10:08.522000,NOAA-NDBC,842,76,918
```
