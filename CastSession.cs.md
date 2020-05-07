CastSession is the main interaction point while the application remains connected with the Cast device.

You obtain a reference to it after a successful connection to a Cast device.

You can read device attributes by obtaining a CastDevice object from the session:

```csharp
CastDevice device = session.GetDevice();
print($"Started session with device. Name: {device.GetFriendlyName()}, " +
	$"ID: {device.GetDeviceId()}, model name: {device.GetModelName()}, device version: {device.GetDeviceVersion()}," +
	$" service port: {device.GetServicePort()}.");
```

You can also obtain a reference to the [Remote media client](https://github.com/NinevaStudios/unitycastdocs/wiki/CastRemoteMediaClient.cs) object that is responsible for the media playback on the Cast device:

```csharp
CastRemoteMediaClient mediaClient = session.GetRemoteMediaClient();
```

You can also check the active input state, device standby state, as well as read and change the volume level and mute state.