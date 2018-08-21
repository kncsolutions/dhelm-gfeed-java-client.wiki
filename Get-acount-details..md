To know the information about which functions are enabled according to your subscription call the following method:
```java
public UserProfile getUserProfile() {
 .....
}
```
>_**Example**_<br/>
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
UserProfile profile=gc.getUserProfile();
System.out.println(profile.userGeneralParams.toString());
```
### The response structure
The `getUserProfile()` method returns `UserProfile`. It contains the following information:<br/>
1. _**`UserGeneralParams userGeneralParams`**_<br/>
2. _**`List<UserAllowedExchanges> userAllowedExchanges`**_<br/>
3. _**`List<UserAllowedFunctions> userAllowedFunctions`**_<br/>
4. _**` UserHistoryLimitation userHistoryLimitation`**_<br/>
5. _**`String message`**_<br/>
