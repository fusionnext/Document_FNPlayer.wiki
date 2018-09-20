# iOS Player Introduction

<a name="Environment"></a>
## 1. Player Preparation

<a name="Environment-Lib"></a>
## 1.1 - get FNPlayerKit.framework
Please put FNPlayerKit.framework in project


## 1.2 - FNPlayerController Initialization
### Init
``` java
/* only support VR Image */
+ (id) launchAsImage:(UIImage*) image;

/* option set to nil for normal player */
+ (id) launchAsVideoPath:(NSString*) path options:(FNPlayerOption*) option;

/* option set to nil for normal player */
+ (id) launchAsVideoURL:(NSURL*) path options:(FNPlayerOption*) option;
```
FNPlayerOption set nil for normal player

### FNPlayerOption
``` java
@property (nonatomic, getter=isVRSupport) BOOL vrSupport; 
//will call play in viewWillAppear.
@property (nonatomic) BOOL autoPlay;                      //  default YES 
//There is no video buffering while you set this value to YES.
@property (nonatomic) BOOL liveRTSPStreaming;             //  default NO
//Will help stop player in viewDidDisappear.
@property (nonatomic) BOOL liveViewAutuShutDown;          //  default YES
@property (nonatomic) BOOL tcpTransport;                  //  default NO

+ (instancetype) defaultOption;
+ (instancetype) defaultVROption;
//  Only vrSupport different
```

## 2. Player Control - FNPlayerController 
FNPlayerController handle the lifecycle of player, play, pause, stop, destroy and etc. One FNPlayerController  could control a player separately

## 2.1 - play
Begins playback of the current item. Same as setting rate to 1.0.

``` java
- (void) play;
```
## 2.2 - pause
Pauses playback. Same as setting rate to 0.0.

``` java
- (void) pause;
```
## 2.3 - loadedTimeRanges
Current movie buffer status. CMTimeRange inside.

``` java
@property (nonatomic, strong, nonnull) NSArray<NSValue*>* loadedTimeRanges;
```
## 2.4 - rate
Indicates the current rate of playback; 0.0 means "stopped", 1.0 means "play at the natural rate".

``` java
@property (nonatomic) float rate;
```
## 2.5 - stop
Stop the video playing

``` java
- (void) stop;
```
## 2.6 - enableVideoController
Show video controller, default = YES, set NO to disable controller.

``` java
@property (nonatomic) BOOL enableVideoController;
```
## 2.7 - prepared
Player is ready or not.

``` java
@property (nonatomic) BOOL prepared;
```
## 2.8 - hiddenTimeInMinisecond
Controller hidden time in millisecond, set 0 to use default value(3000 ms).

``` java
@property (nonatomic) CGFloat hiddenTimeInMinisecond;
```
## 2.9 - playBackVolume
0.0 ~ 1.0, 0 for mute, or no audio support.

``` java
@property (nonatomic) float playBackVolume;
```
## 2.10 - addPeriodicTimeObserverForInterval:queue:usingBlock:
Periodic to notify user current time.

``` java
- (void)addPeriodicTimeObserverForInterval:(CMTime)interval queue:(nullable dispatch_queue_t)queue usingBlock:(void (^ _Nullable)(CMTime))block;
```
## 2.11 - currentTime
Get current time(second).

``` java
- (CMTime)currentTime;
```
## 2.12 - captureCurrentFrame
Capture current frame in player view. Image size depends on player.view.bounds.

``` java
- (nullable UIImage*) captureCurrentFrame;
```
## 2.13 - seekToTime:
Seek Player time(second).

``` java
- (void) seekToTime:(CMTime)time;
```
## 2.14 - resolution
Resolution info in metaData. Ex: 1920x1080.

``` java
- (nullable NSString*) resolution;
```
## 2.15 - duration
Duration info in metaData.(second)

``` java
- (CMTime) duration;
```

## 3. VR Player Control - FNPlayerController
Support for both VR player and VR Image.

## 3.1 - displayMode
Switch VR display mode.

``` java
@property (nonatomic, assign) FN360ModeDisplay     displayMode;
```
|    FN360ModeDisplay |                            Description                                               |
| ------------------------- | ----------------------------------------------------------------- |
| FN360ModeDisplayNormal       | Normal display mode, there is only one screen                     |                        
| FN360ModeDisplayGlass        | There are two screen, it is used for VR glasses                   |
| FN360ModeDisplaySegment4 | There are 4 screen                                                |

## 3.2 - projectionMode
Switch VR projection mode.

``` java
@property (nonatomic, assign) FN360ModeProjection  projectionMode;
```
|    FN360ModeProjection|                            Description                            |
| ------------------------- | ----------------------------------------------------------------- |
| FN360ModeProjectionSphereDown| Dewarp video by one len and render to VR view with len direct to bottom|                                  
| FN360ModeProjectionSphereFront | Dewarp video by one len and render to VR view with len direct to front|    
| FN360ModeProjectionSphere | Dewarp video by one len and render to VR view with len direct to upper|    
| FN360ModeProjectionFullSphereDown| Dewarp video by two lens and render to VR view with len direct to  bottom|                        
| FN360ModeProjectionFullSphereFront| Dewarp video by two lens and render to VR view with len direct to  front|                        
| FN360ModeProjectionFullSphere| Dewarp video by two lens and render to VR view with len direct to  upper|                        
| FN360ModeProjectionBallFullSphereDown| Dewarp video and render to ball view with len direct to bottom|                                            
| FN360ModeProjectionBallFullSphereFront| Dewarp video and render to ball view with len direct to front|    
| FN360ModeProjectionBallFullSphere| Dewarp video and render to ball view with len direct to upper|    
| FN360ModeProjectionDome230Down| Fisheyes video and render to VR view with len direct to bottom|                        
| FN360ModeProjectionDome230Front|  Fisheyes video and render to VR view with len direct to front|  
| FN360ModeProjectionDome230Upper|  Fisheyes video and render to VR view with len direct to upper|
| FN360ModeProjectionDome230DualDown| Fisheyes video and render to VR view with len direct to bottom|                        
| FN360ModeProjectionDome230DualFront|  Fisheyes video and render to VR view with len direct to front|  
| FN360ModeProjectionDome230DualUpper|  Fisheyes video and render to VR view with len direct to upper|  
| FN360ModeProjectionDome180Down| Fisheyes video and render to VR view with len direct to bottom|                        
| FN360ModeProjectionDome180Upper|  Fisheyes video and render to VR view with len direct to upper|  
| FN360ModeProjectionDomeBallDown| Fisheyes video and render to ball view with len direct to bottom|                         
| FN360ModeProjectionDomeBallFront| Fisheyes video and render to ball view with len direct to front|  
| FN360ModeProjectionDomeBallUpper| Fisheyes video and render to ball view with len direct to upper|  
| FN360ModeProjectionDomeBallDualDown| Fisheyes video and render to ball view with len direct to bottom|                         
| FN360ModeProjectionDomeBallDualFront| Fisheyes video and render to ball view with len direct to front|  
| FN360ModeProjectionDomeBallDualUpper| Fisheyes video and render to ball view with len direct to upper|
| FN360ModeProjectionPlaneFit| Display the original video                     |                        
| FN360ModeProjectionPlaneCrop| Display the original video and crop to screen size                  |
| FN360ModeProjectionPlaneFull| Display the original video and fit to screen size                |                                    
| FN360ModeProjectionAsteroid| Dewarp video and render to asteroid mode                     |  
## 3.3 - interactiveMode
Switch VR interactive mode.
``` java
@property (nonatomic, assign) FN360ModeInteractive interactiveMode;
```
|    FN360ModeInteractive|                            Description                                               |
| ------------------------- | ----------------------------------------------------------------- |
| FN360ModeInteractiveMotion| Control VR view by G-Sensor                                          |                        
| FN360ModeInteractiveTouch|  Control VR view by touch screen                                      |
| FN360ModeInteractiveMotionWithTouch|  Control VR view by touch screen and G-sensor             | 
``` java
    public static final int SURFACE_BEST_FIT = 0;
    public static final int SURFACE_FILL = 1;
    public static final int SURFACE_FIT_HORIZONTAL = 2;
    public static final int SURFACE_FIT_VERTICAL = 3;
    public static final int SURFACE_16_9 = 4;
    public static final int SURFACE_4_3 = 5;
    public static final int SURFACE_ORIGINAL = 6;
```
<a name="FNVideoView-setOnFNVideoViewListener"></a>
## 2.2 - setOnFNVideoViewListener
Monitor the state of video view

``` java
// Could call in any thread 
public void setOnFNVideoViewListener(OnFNVideoViewListener listener);
```

|  Param   |                           Description                           |
| -------- | --------------------------------------------------------------- |
| listener | Instantiation [OnFNVideoViewListener](#OnFNVideoViewListener) |

**Example:**

``` java
OnFNVideoViewListener mFNVideoViewListener = new OnFNVideoViewListener() {
    // ...
});
// Could call in any thread 
mVideoView.setOnFNVideoViewListener(mFNVideoViewListener);
```

<a name="FNVideoView-playWithPath"></a>
## 2.3 - play(String path)
Play the specific video 
``` java
// Could call in any thread 
public void play(String path);
```

<a name="FNVideoView-play"></a>
## 2.4 - play
Play the video
``` java
// Could call in any thread 
public void play();
```
<a name="FNVideoView-pause"></a>
## 2.5 - pause
Pause the video

``` java
// Could call in any thread 
public void pause();
```

<a name="FNVideoView-stop"></a>
## 2.6 - stop
Stop the video playing
``` java
// Could call in any thread 
public void stop();
```

<a name="FNVideoView-seekTo"></a>
## 2.7 - seekTo
Seek video to specific position

``` java
// Could call in any thread 
public void seekTo(long milliSecond);
```

**Example:**

``` java
        if (mVideoView!= null) {
            mVideoView.seekTo(milliSecond);
        }
```

<a name="FNVideoView-destroy"></a>
## 2.8 - destroy
Destroy the video view 

``` java
// Could call in any thread 
public void destroy()
```

**Example:**

``` java
    @Override
    public void destroy() {
        FNLog.i(TAG, "destroy()");
        if (mVideoView!= null) {
            mVideoView.destroy();
        }
    }
```

<a name="FNVideoView-takeSnapshot"></a>
## 2.9 - takeSnapshot
Get the current video frame

``` java
public byte[] takeSnapshot();
```

**Example:**

``` java
if (mVideoView!= null) {
            return mVideoView.takeSnapshot();
        } else {
            return null;
}
```

<a name="OnFNVideoViewListener"></a>
## 3. Video state monitor - OnFNVideoViewListener

<a name="OnFNVideoViewListener-onPlaying"></a>
## 3.1 - onPlaying
Video player is in playing state

``` java
void onPlaying(FNVideoView fnVideoView);
```

**Example:**

``` java
@Override
public void onPlaying(FNVideoView fnVideoView) {
 // Video is playing, refresh UI to playing state
}
```

<a name="OnFNVideoViewListener-onTimeChange"></a>
## 3.2 - onTimeChange
Monitor the current position and duration of video 

``` java
void onTimeChange(FNVideoView fnVideoView, long time, long length);
```

|  Param   |                                            Description                                             |    Note    |
| -------- | -------------------------------------------------------------------------------------------------- | ---------- |
| time | the current position of video |            |
| length | the duration of video                                                                                                                               |            |

**Example:**

``` java
  @Override
    public void onTimeChange(FNVideoView fnVideoView, long time, long length) {
        int iLength = (int) (length / 1000);
        int iTime = (int) (time / 1000);
        sb.setMax(iLength);
        sb.setProgress(iTime);
        txtTime.setText(formatDuration(iTime));
        txtLength.setText(formatDuration(iLength));
        if (onPlayerListener != null) {
            onPlayerListener.onTimeChange(time, length);
        }
    }
```

<a name="OnFNVideoViewListener-onPause"></a>
## 3.3 - onPause
Video player is in pause state.

``` java
 void onPause(FNVideoView fnVideoView);
```

**Example:**

``` java
@Override
public void onPause(FNVideoView fnVideoView) {
 // Video is paused, refresh UI to pause state
}
```

<a name="OnFNVideoViewListener-onStop"></a>
## 3.4 - onStop
Video player is in stop state.

``` java
void onStop(FNVideoView fnVideoView);
```

**Example:**

``` java
@Override
public void onStop(FNVideoView fnVideoView) {
 // Video is stopped, refresh UI to stop state
}
```

<a name="OnFNVideoViewListener-onCompletion"></a>
## 3.5 - onCompletion
Video is finished

``` java
void onCompletion(FNVideoView fnVideoView);
```

**Example:**

``` java
@Override
public void onCompletion(FNVideoView fnVideoView) {
 // Video is finished, refresh UI to completion state
}
```

<a name="OnFNVideoViewListener-onError"></a>
## 3.6 - onError
There is an error for video player

``` java
void onError(FNVideoView fnVideoView);
```

**Example:**

``` java
@Override
public void onError(FNVideoView fnVideoView) {
 // Video is error, refresh UI to error state
}
```
# iOS Player Introduction

<a name="Environment"></a>
## 1. Player Preparation

<a name="Environment-Lib"></a>
## 1.1 - get FNPlayerKit.framework
Please put FNPlayerKit.framework in project


## 1.2 - FNPlayerController Initialization
### Init
``` java
/* only support VR Image */
+ (id) launchAsImage:(UIImage*) image;

/* option set to nil for normal player */
+ (id) launchAsVideoPath:(NSString*) path options:(FNPlayerOption*) option;

/* option set to nil for normal player */
+ (id) launchAsVideoURL:(NSURL*) path options:(FNPlayerOption*) option;
```
FNPlayerOption set nil for normal player

### FNPlayerOption
``` java
@property (nonatomic, getter=isVRSupport) BOOL vrSupport; 
//will call play in viewWillAppear.
@property (nonatomic) BOOL autoPlay;                      //  default YES 
//There is no video buffering while you set this value to YES.
@property (nonatomic) BOOL liveRTSPStreaming;             //  default NO
//Will help stop player in viewDidDisappear.
@property (nonatomic) BOOL liveViewAutuShutDown;          //  default YES
@property (nonatomic) BOOL tcpTransport;                  //  default NO

+ (instancetype) defaultOption;
+ (instancetype) defaultVROption;
//  Only vrSupport different
```

## 2. Player Control - FNPlayerController 
FNPlayerController handle the lifecycle of player, play, pause, stop, destroy and etc. One FNPlayerController  could control a player separately

## 2.1 - play
Begins playback of the current item. Same as setting rate to 1.0.

``` java
- (void) play;
```
## 2.2 - pause
Pauses playback. Same as setting rate to 0.0.

``` java
- (void) pause;
```
## 2.3 - loadedTimeRanges
Current movie buffer status. CMTimeRange inside.

``` java
@property (nonatomic, strong, nonnull) NSArray<NSValue*>* loadedTimeRanges;
```
## 2.4 - rate
Indicates the current rate of playback; 0.0 means "stopped", 1.0 means "play at the natural rate".

``` java
@property (nonatomic) float rate;
```
## 2.5 - stop
Stop the video playing

``` java
- (void) stop;
```
## 2.6 - enableVideoController
Show video controller, default = YES, set NO to disable controller.

``` java
@property (nonatomic) BOOL enableVideoController;
```
## 2.7 - prepared
Player is ready or not.

``` java
@property (nonatomic) BOOL prepared;
```
## 2.8 - hiddenTimeInMinisecond
Controller hidden time in millisecond, set 0 to use default value(3000 ms).

``` java
@property (nonatomic) CGFloat hiddenTimeInMinisecond;
```
## 2.9 - playBackVolume
0.0 ~ 1.0, 0 for mute, or no audio support.

``` java
@property (nonatomic) float playBackVolume;
```
## 2.10 - addPeriodicTimeObserverForInterval:queue:usingBlock:
Periodic to notify user current time.

``` java
- (void)addPeriodicTimeObserverForInterval:(CMTime)interval queue:(nullable dispatch_queue_t)queue usingBlock:(void (^ _Nullable)(CMTime))block;
```
## 2.11 - currentTime
Get current time(second).

``` java
- (CMTime)currentTime;
```
## 2.12 - captureCurrentFrame
Capture current frame in player view. Image size depends on player.view.bounds.

``` java
- (nullable UIImage*) captureCurrentFrame;
```
## 2.13 - seekToTime:
Seek Player time(second).

``` java
- (void) seekToTime:(CMTime)time;
```
## 2.14 - resolution
Resolution info in metaData. Ex: 1920x1080.

``` java
- (nullable NSString*) resolution;
```
## 2.15 - duration
Duration info in metaData.(second)

``` java
- (CMTime) duration;
```

## 3. VR Player Control - FNPlayerController
Support for both VR player and VR Image.

## 3.1 - displayMode
Begins playback of the current item. Same as setting rate to 1.0.

``` java
@property (nonatomic, assign) FN360ModeDisplay     displayMode;
```
## 3.1 - projectionMode
Begins playback of the current item. Same as setting rate to 1.0.

``` java
@property (nonatomic, assign) FN360ModeProjection  projectionMode;
```
## 3.1 - play
Begins playback of the current item. Same as setting rate to 1.0.

``` java
@property (nonatomic, assign) FN360ModeDisplay     displayMode;
```
``` java
    public static final int SURFACE_BEST_FIT = 0;
    public static final int SURFACE_FILL = 1;
    public static final int SURFACE_FIT_HORIZONTAL = 2;
    public static final int SURFACE_FIT_VERTICAL = 3;
    public static final int SURFACE_16_9 = 4;
    public static final int SURFACE_4_3 = 5;
    public static final int SURFACE_ORIGINAL = 6;
```
<a name="FNVideoView-setOnFNVideoViewListener"></a>
## 2.2 - setOnFNVideoViewListener
Monitor the state of video view

``` java
// Could call in any thread 
public void setOnFNVideoViewListener(OnFNVideoViewListener listener);
```

|  Param   |                           Description                           |
| -------- | --------------------------------------------------------------- |
| listener | Instantiation [OnFNVideoViewListener](#OnFNVideoViewListener) |

**Example:**

``` java
OnFNVideoViewListener mFNVideoViewListener = new OnFNVideoViewListener() {
    // ...
});
// Could call in any thread 
mVideoView.setOnFNVideoViewListener(mFNVideoViewListener);
```

<a name="FNVideoView-playWithPath"></a>
## 2.3 - play(String path)
Play the specific video 
``` java
// Could call in any thread 
public void play(String path);
```

<a name="FNVideoView-play"></a>
## 2.4 - play
Play the video
``` java
// Could call in any thread 
public void play();
```
<a name="FNVideoView-pause"></a>
## 2.5 - pause
Pause the video

``` java
// Could call in any thread 
public void pause();
```

<a name="FNVideoView-stop"></a>
## 2.6 - stop
Stop the video playing
``` java
// Could call in any thread 
public void stop();
```

<a name="FNVideoView-seekTo"></a>
## 2.7 - seekTo
Seek video to specific position

``` java
// Could call in any thread 
public void seekTo(long milliSecond);
```

**Example:**

``` java
        if (mVideoView!= null) {
            mVideoView.seekTo(milliSecond);
        }
```

<a name="FNVideoView-destroy"></a>
## 2.8 - destroy
Destroy the video view 

``` java
// Could call in any thread 
public void destroy()
```

**Example:**

``` java
    @Override
    public void destroy() {
        FNLog.i(TAG, "destroy()");
        if (mVideoView!= null) {
            mVideoView.destroy();
        }
    }
```

<a name="FNVideoView-takeSnapshot"></a>
## 2.9 - takeSnapshot
Get the current video frame

``` java
public byte[] takeSnapshot();
```

**Example:**

``` java
if (mVideoView!= null) {
            return mVideoView.takeSnapshot();
        } else {
            return null;
}
```

<a name="OnFNVideoViewListener"></a>
## 3. Video state monitor - OnFNVideoViewListener

<a name="OnFNVideoViewListener-onPlaying"></a>
## 3.1 - onPlaying
Video player is in playing state

``` java
void onPlaying(FNVideoView fnVideoView);
```

**Example:**

``` java
@Override
public void onPlaying(FNVideoView fnVideoView) {
 // Video is playing, refresh UI to playing state
}
```

<a name="OnFNVideoViewListener-onTimeChange"></a>
## 3.2 - onTimeChange
Monitor the current position and duration of video 

``` java
void onTimeChange(FNVideoView fnVideoView, long time, long length);
```

|  Param   |                                            Description                                             |    Note    |
| -------- | -------------------------------------------------------------------------------------------------- | ---------- |
| time | the current position of video |            |
| length | the duration of video                                                                                                                               |            |

**Example:**

``` java
  @Override
    public void onTimeChange(FNVideoView fnVideoView, long time, long length) {
        int iLength = (int) (length / 1000);
        int iTime = (int) (time / 1000);
        sb.setMax(iLength);
        sb.setProgress(iTime);
        txtTime.setText(formatDuration(iTime));
        txtLength.setText(formatDuration(iLength));
        if (onPlayerListener != null) {
            onPlayerListener.onTimeChange(time, length);
        }
    }
```

<a name="OnFNVideoViewListener-onPause"></a>
## 3.3 - onPause
Video player is in pause state.

``` java
 void onPause(FNVideoView fnVideoView);
```

**Example:**

``` java
@Override
public void onPause(FNVideoView fnVideoView) {
 // Video is paused, refresh UI to pause state
}
```

<a name="OnFNVideoViewListener-onStop"></a>
## 3.4 - onStop
Video player is in stop state.

``` java
void onStop(FNVideoView fnVideoView);
```

**Example:**

``` java
@Override
public void onStop(FNVideoView fnVideoView) {
 // Video is stopped, refresh UI to stop state
}
```

<a name="OnFNVideoViewListener-onCompletion"></a>
## 3.5 - onCompletion
Video is finished

``` java
void onCompletion(FNVideoView fnVideoView);
```

**Example:**

``` java
@Override
public void onCompletion(FNVideoView fnVideoView) {
 // Video is finished, refresh UI to completion state
}
```

<a name="OnFNVideoViewListener-onError"></a>
## 3.6 - onError
There is an error for video player

``` java
void onError(FNVideoView fnVideoView);
```

**Example:**

``` java
@Override
public void onError(FNVideoView fnVideoView) {
 // Video is error, refresh UI to error state
}
```
