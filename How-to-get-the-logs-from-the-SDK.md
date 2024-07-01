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
print(IPConfiguration.sharedInstance.log)
...
```

