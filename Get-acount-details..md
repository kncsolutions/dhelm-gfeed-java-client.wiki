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