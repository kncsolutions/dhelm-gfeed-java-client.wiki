To get market data on every predefined interval, you have to subscribe to real time snapshot data. In response it will return market data on every specified period. The method is:<br/>
```java
public SubscribeSnapshotResponse getRealTimeSnapshotData(String exchange,String instrumentIdentifier,
		String periodicity) {
	......................
}
```
or
```java
public SubscribeSnapshotResponse getRealTimeSnapshotData(String exchange,String instrumentIdentifier,
		 String periodicity,Map<String,Boolean> optionalParams) {
	.....................
}


```