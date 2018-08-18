To get the  last snapshot of  last snapshot of multiple symbols in a single call one of the following method can be called.
```java
public QuoteSnapshotList getQutoteSnapshot(String exchange
                         ,String [] instrumentIdentifiers) {
......
}
``` 
or
```java
public QuoteSnapshotList getQutoteSnapshot(String exchange,
                        String [] instrumentIdentifiers,
                     Map<String,String> optionalParams) {
......
}
``` 
The first one is for default settings and in the second one optional parameters can be passed.<br/> 
