To extract  data in filtered way, certain details are necessary. E.g. to extract the listed instruments for an exchange in a filtered way, you have to pass certain [optional parameters](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange#get-filtered-list-of-instruments).<br/>
In this section, the guidelines to extract the valid values for optional parameters is described.<br/>
## Get Instrument Types
The instruments listed in an exchange might have **instrument type ** associated with it.E.g. _**OPTIDX, FUTIDX**_. To get the list of valid instrument types call the following method:
```java
public InstrumentTypesResponse getInstumentTypes(String exchange) {
......
}
```
