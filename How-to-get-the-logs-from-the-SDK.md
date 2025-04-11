# Debugging with IPification

## Android
### Enabling Debug Mode

To enable debug mode for IPification, add the following code snippet within your initialization function:

```kotlin
private fun initIPification() {
    // Enable debug mode for IPification
    IPConfiguration.getInstance().debug = true
}
```

### Retrieving and Printing Logs
To retrieve and print logs, include the following code in the callback of the IPification function:

```kotlin
...
// Retrieve and print logs in the IPification callback
Log.d("IP Logs", IPLogs.getInstance().LOG)
...
```
for example:

```
val authCallback = object : IPificationCallback
{
    override fun onSuccess(authResponse: AuthResponse) {
        // received code, call your Token Exchange API with {authResponse.getCode()} (2.3)
        Log.d("IP Logs", IPLogs.getInstance().LOG)
    }
    override fun onError(error: IPificationError) {
        // error, handle it with another auth service
        Log.d("IP Logs", IPLogs.getInstance().LOG)
    }
    override fun onIMCancel() {
        // hide loading view , or do nothing
    }
}
```
## iOS

### Enabling Debug Mode

To enable debug mode for IPification, add the following code snippet within your initialization function:

```swift
func initIPification() {
    // Enable debug mode for IPification
    IPConfiguration.sharedInstance.debug = true
}
```

### Retrieving and Printing Logs
To retrieve and print logs, include the following code in the callback of the IPification function:

```swift
...
// Retrieve and print logs in the IPification callback
print(IPLogs.sharedInstance.log)
...
```
for example:
```
authorizationService.callbackSuccess = { (response) -> Void in   
    if(response.getCode() != nil){
        // call your Token Exchange API with {response.getCode()}
    }else{
        // problem, fallback it to another auth service flow
    }
    print(IPLogs.sharedInstance.log)
}
authorizationService.callbackFailed = { (error) -> Void in
    // problem, fallback to another auth service flow
    print(IPLogs.sharedInstance.log)
}
```
