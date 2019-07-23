# Metrics Engine Service
The Metrics Engine Service provides an API to query ElasticSearch for information contained in debug logs collected by FileBeat.

- 3 different types of logs (data type) are currently supported:
  - [Latency](#latency)
  - [IngressPacketStats](#ingressPacketStats)
  - [MobilityEvent](#mobilityEvent)
<br>
<br>
      
## API Endpoints
- [metrics](#metrics)

### metrics
#### implemented
Endpoint | Description 
--------------|---------------------------
GET /metrics?startTime={}&stopTime={} | returns info for all data types in the network 
GET /metrics/{dataType}?startTime={}&stopTime={} | returns info for a single data type
GET /metrics/{dataType}/{dest}?startTime={}&stopTime={} | returns info for a single destination element
GET /metrics/{dataType}/{dest}/{src}?startTime={}&stopTime={} | returns info for a single source element
<br>
datatype/dest/src/startTime/stopTime are all strings<br>
datatype/des/src can be wildcarded using *<br>
startTime and stopTime can be omitted, see the Default-Values section.
<br>

## Data model 
- [Metrics Engine Service](#Metrics-Engine-Service)
  - [API Endpoints](#API-Endpoints)
    - [metrics](#metrics)
      - [implemented](#implemented)
  - [Data model](#Data-model)
    - [DataResponse](#DataResponse)
    - [Data](#Data)
<br>

### DataResponse
API defined | type | Description
--------------|----------------------------|-----------
Dest | string - Element Name | Unique element (pod) that logged the received metric 
DataType | string - Data type | Type of log
Src | string - Element Name | Unique element (pod) that originated the metric logged
Timestamp | string - Time | system time at which the metric was logged
Data | Data | Information unique to the DataType of the log
<br>

### Data
API defined | type | Description
--------------|----------------------------|-----------
Rx | integer | Number of packets received
RxBytes | integer | Number of bytes received
Throughput | float | Bytes received in Mbps
Packet-Loss | string | Packet loss percentage received
Latency | integer | Latency measure in ms
NewPoa | string | New poa affected by a mobility event
OldPoa | string | Old poa affected by a mobility event


## Data structure usage per DataType
Each DataType uses the Data structure differently in the response by populating only the json fields it supports. Here is a list of those json fields for each DataType:

### Latency
- Latency

### IngressPacketStats
- Rx
- RxBytes
- Throughput
- Packet-Loss

### MobilityEvent
- NewPoa
- OldPoa

## Parameters
- startTime
- stopTime
string format supporting: "2019-07-23T18:27:20.575Z" or "now" or "now-{integer}[s/m/h/d]"

## Default Values
- dataType: all (wildcard *)
- dest: all (wildcard *)
- src: all (wildcard *)
- startTime: now-1m (starting time is for the last minute of logs)
- stopTime: now

## Examples
- v1/metrics?startTime=now-6s
- v1/metrics/latency?startTime=now-100s&stopTime=now-10s
- v1/metrics/\*/\*/\*
- v1/metrics/latency/ue1/zone1-edge1?startTime=2019-07-23T18:27:20.575Z&stopTime=2019-07-23T18:28:20.575Z


