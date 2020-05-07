RemoteMediaClient object is responsible for the media playback on the connected Cast device.

To play a media file on the Cast device, you will have to load the RemoteMediaClient, providing the necessary data. You can also optionally provide whether to autoplay the media after it is loaded, as well as provide a time interval from which to play the data (for videos and audio files) and playback speed (from 0.5 to 2).

```csharp
var mediaData = new CastMediaData
{
	title = _selectedVideoInfo.title,
	subtitle = _selectedVideoInfo.subtitle,
	dataUrl = _selectedVideoInfo.videoUrl,
	previewImageUrl = _selectedVideoInfo.imageUrl,
	mimeType = "videos/mp4",
	mediaType = MediaType.Movie,
	streamType = StreamType.Buffered
};

var mediaClient = _currentCastSession.GetRemoteMediaClient();
mediaClient.LoadMedia(mediaData);
```

You can also call `Play`, `Pause` and `Stop` methods to influence the playback of the media.

***Note!*** After `Stop` is called, you will have to `LoadMedia` again before playing it.

You can also modify the playback rate at any time using the `SetPlaybackRate` method and providing a value between 0.5 and 2.