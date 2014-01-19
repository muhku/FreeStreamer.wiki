# FreeStreamer FAQ

## Is it possible to control volume programmatically?

As far as I know, controlling the device volume is not fully available for iOS application developers (probably for safety reasons, think about the possible hearing damage by programming errors).

So you can either stick to [MPVolumeView](https://developer.apple.com/library/ios/documentation/mediaplayer/reference/MPVolumeView_Class/Reference/Reference.html) and let the user control the volume, or, you can directly set the volume using an audio queue like this:

``
AudioQueueSetParameter(audioQueue, kAudioQueueParam_Volume, Level);
``

The level parameter is between 0.0 to 1.0. The problem with this approach, though, is that the maximum volume is still constrained by the system volume.

If you are interested in utilising this approach, see [Issue 27](https://github.com/muhku/FreeStreamer/issues/27).