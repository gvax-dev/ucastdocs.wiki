CastManager should be initialized before you try to interact with the Cast functionality!

```csharp
private void Initialize()
{
	CastManager.Initialize(CastApplicationId, OnCastConnected, OnCastDisconnected);
}

...

private void OnCastConnected(CastSession session)
{
	//Handle current CastSession here
}

private void OnCastDisconnected(string message)
{
	//Handle message here
}

```

CastManager is initialized with the application ID obtained from the Cast console after registering the application.
At this point, you also provide two callbacks to handle a successful connection and disconnection.

After a successful connection, you will be able to work with the [CastSession](https://github.com/NinevaStudios/unitycastdocs/wiki/CastSession.cs) object to extract the necessary information about the connection, as well as interact directly with the connected device.

Call the `CastManager.ShowCastController` method when you want to show the native view, containing the cast button.
You can provide a short title, as well as an optional image to display on the native view:

```csharp
CastManager.ShowCastController("Cast button will be shown once a device is discovered", imageLoader.ImageTexture);
```

The native view can be dismissed by user (native back button on Android and custom back button on the view for iOS).
The native view will be automatically closed after a successful connection.

You can also manually finish the current [CastSession](https://github.com/NinevaStudios/unitycastdocs/wiki/CastSession.cs) with an option to either keep or stop casting on the current device:

```csharp
CastManager.EndCurrentSession(true);
```