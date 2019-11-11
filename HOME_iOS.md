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

/// Default 0. If vfps less than or equal to minimumVFPS, will trigger lowVFPSMaxCount.
@property(nonatomic) float minimumVFPS;
/// Default 0, value <=0 means don't check.
@property(nonatomic) NSTimeInterval checkStatusInterval;
/// Default 0, value <=0 means don't check. If reached lowVFPSMaxCount, will trigger drop frames.
@property(nonatomic) int lowVFPSMaxCount;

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

## 2.16 - vfps
Video output frames per second.

``` java
- (float)vfps;
```

## 2.17 - dropFramesObserver
true = drop start, false = drop end.

``` java
@property (copy) void (^ _Nullable dropFramesObserver)(BOOL);

example:

playerOption.minimumVFPS = 10
playerOption.checkStatusInterval = 1 
playerOption.lowVFPSMaxCount = 3
//Check the VFPS every second. If VFPS lower than 10 three times continuously, trigger dropFramesObserver.
player.dropFramesObserver = ^(BOOL drop) {
    if (drop) {
        //black
    } else {
        //normal
    }
};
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
| FN360ModeProjectionSphereDownUpsideDown| (Winplus mode)Dewarp video by one len and render to VR view with len direct to upper|                                  
| FN360ModeProjectionSphereFrontUpsideDown| (Winplus mode)Dewarp video by one len and render to VR view with len direct to front |                                  
| FN360ModeProjectionSphereUpsideDown| (Winplus mode)Dewarp video by one len and render to VR view with len direct to bottom |                                  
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

## 3.4 - dragDistanceX: distanceY:
Control vr player display area.
distanceX > 0 for pan gesture direction right, distanceY > 0 for pan gesture down.
distanceX < 0 for pan gesture direction left, distanceY < 0 for pan gesture up.

``` java
- (void) dragDistanceX:(float)distanceX distanceY:(float)distanceY;
```

Example:
``` java
[_player dragDistanceX:10 distanceY:-10];
```

## 4. Video state monitor - Notification

``` java
extern NSString *_Nonnull const FNPlayerDidPlayToEndTimeNotification;
extern NSString *_Nonnull const FNPlayerPlaybackStalledNotification;
extern NSString *_Nonnull const FNPlayerFailedToPlayToEndTimeErrorKey;
extern NSString *_Nonnull const FNPlayerPlayerPreparedNotification;
extern NSString *_Nonnull const FNPlayerDidShutDownNotification;
// notification userInfo key
extern NSString *_Nonnull const FNPlayerPlaybackDidFinishReasonUserInfoKey;

```

**Example:**

``` java
[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(onPrepared) name:FNPlayerPlayerPreparedNotification object:nil];
```

## 5. Download thumbnail - FNPMediaInfoManager
## 5.1 - Download Thumb
Set top YES to download first.
``` java
- (void)downloadTumbInfo:(id) userInfo FromPath:(NSString*) filePath toPath:(NSString*) destPath atTop:(BOOL) top;
```
## 5.2 - Stop Download
Set nil to clean all,
``` java
- (void)stopDownloadThumbFromPath:(NSString*) filePath;
```
## 5.3 - State
Set delegate to get download state.
``` java
@property (nonatomic, weak) id<FNPMediaInfoManagerDelegate> delegate;
- (void) onThumbGet:(id)userInfo
           destPath:(NSString *)destPath
            srcPath:(NSString *)srcPath
            sizeNow:(long long)sizeNow
            sizeAll:(long long)sizeAll
           fileInfo:(NSDictionary *)fileInfo
              isIdr:(BOOL)isIdr
             status:(FNPDataTransferStatus)status;
typedef enum {
    FNP_DOWNLOADING = 0,
    FNP_DOWNLOADED = 1,
    FNP_DOWNLOAD_STOP = 2,
    FNP_DOWNLOAD_CANNOT_STOP = 3,
    FNP_DOWNLOAD_FILE_CREATE_FAIL = 4,
    FNP_DOWNLOAD_SOURCE_NOT_FOUND = 5,
    FNP_DOWNLOAD_NOT_SUPPORT = 6,
    FNP_DOWNLOAD_FAIL = 7
} FNPDataTransferStatus;
```