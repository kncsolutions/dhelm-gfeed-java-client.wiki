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
Following information can be found from this field:<br/>

| Variable Name | Type |
|:---:|:---:|
| **_allowedBandwidthPerHour_** |double |
| **_allowedBandwidthPerMonth_** |double |
| **_allowedCallsPerHour_** |int |
| **_allowedCallsPerMonth_** |int |
| **_expireon_** |long |
| **_isEnabled_** |boolean |

>_**Example**_<br/>
>`System.out.println(profile.userGeneralParams.isEnabled);`<br/>
[NB: The _**expireon**_  field provides the expiration date in unixtimestamp. To get the expiration date in human readable format use the `getExpirationDate()` method.
>Example:
>`System.out.println(profile.userGeneralParams.getExpirationDate()`);
]


2. _**`List<UserAllowedExchanges> userAllowedExchanges`**_<br/>
This collection contains allowed exchanges and their limitations. Each `UserAllowedExchanges` element contains the following information:<br/>

| Variable Name | Type |
|:---:|:---:|
| **_allowedInstruments_** |int |
| **_delay_** |long |
| **_exchange_** |String |
>Example:
>`System.out.println(profile.userAllowedExchanges.get(0).exchange`);


3. _**`List<UserAllowedFunctions> userAllowedFunctions`**_<br/>
This collection contains the available functions their enabled/disabled  status  as per subscription. Each `UserAllowedFunctions` element contains the following information.

| Variable Name | Type |
|:---:|:---:|
| **_functionName_** |String |
| **_isEnabled_** |boolean |

>Example:
>`System.out.println(profile.userAllowedFunctions.get(0).functionName`);
>`System.out.println(profile.userAllowedFunctions.get(0).isEnabled`);

4. _**` UserHistoryLimitation userHistoryLimitation`**_<br/>
5. _**`String message`**_<br/>
