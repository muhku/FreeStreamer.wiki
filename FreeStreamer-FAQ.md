## Is it possible to control volume programmatically?

As far as I know, controlling the device volume is not fully available for iOS application developers (probably for safety reasons, think about the possible hearing damage by programming errors).

So you can either stick to [MPVolumeView](https://developer.apple.com/library/ios/documentation/mediaplayer/reference/MPVolumeView_Class/Reference/Reference.html) and let the user control the volume, or, you can directly set the volume using the following method in FSAudioStream:

`- (void)setVolume:(float)volume;`

The volume parameter is between 0.0 to 1.0. Note that with this approach, though, the maximum volume is constrained by the system volume.

## Is it possible to customize the stream buffer sizes?

Yes. Use FSStreamConfiguration and use initWithConfiguration to create the stream:

<pre>
FSStreamConfiguration myConfig = makeFreeStreamerDefaultConfiguration();
    
myConfig.httpConnectionBufferSize /= 2;
    
FSAudioStream *stream = [[FSAudioStream alloc] initWithConfiguration:myConfig];
</pre> 