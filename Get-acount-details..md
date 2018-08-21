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
>Example:<br/>
>`System.out.println(profile.userAllowedExchanges.get(0).exchange`);


3. _**`List<UserAllowedFunctions> userAllowedFunctions`**_<br/>
This collection contains the available functions their enabled/disabled  status  as per subscription. Each `UserAllowedFunctions` element contains the following information.

| Variable Name | Type |
|:---:|:---:|
| **_functionName_** |String |
| **_isEnabled_** |boolean |

>Example:<br/>
>`System.out.println(profile.userAllowedFunctions.get(0).functionName`);
>`System.out.println(profile.userAllowedFunctions.get(0).isEnabled`);

4. _**` UserHistoryLimitation userHistoryLimitation`**_<br/>
Information about historical data access limitation can be found here. The fields are:<br/>

| Variable Name | Type |
|:---:|:---:|
| **_isTickEnabled_**|boolean|
| **_isDayEnabled_**|boolean|
| **_isWeekEnabled_**|boolean|
|**_isMonthEnabled_**|boolean|
|**_maxEOD_**|int|
|**_maxIntraday_**|int|
|**_isHour_1Enabled_**|boolean|
|**_isHour_2Enabled_**|boolean|
|**_isHour_3Enabled_**|boolean|
|**_isHour_4Enabled_**|boolean|
|**_isHour_6Enabled_**|boolean|
|**_isHour_8Enabled_**|boolean|
|**_isHour_12Enabled_**|boolean|
|**_isMinute_1Enabled_**|boolean|
|**_isMinute_2Enabled_**|boolean|
|**_isMinute_3Enabled_**|boolean|
|**_isMinute_4Enabled_**|boolean|
|**_isMinute_5Enabled_**|boolean|
|**_isMinute_6Enabled_**|boolean|
|**_isMinute_10Enabled_**|boolean|
|**_isMinute_12Enabled_**|boolean|
|**_isMinute_15Enabled_**|boolean|
|**_isMinute_20Enabled_**|boolean|
|**_isMinute_30Enabled_**|boolean|
|**_maxTicks_**|int|

>Example:<br/>
>`System.out.println(profile.userHistoryLimitation.isDayEnabled`);
5. _**`String message`**_<br/>
For a valid response the message must be equal to `Constants.USER_PROFILE_LIMITATION_MESSAGE`.
