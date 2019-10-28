# Android VR Player Introduction

<a name="Environment"></a>
## 1. Player Preparation

<a name="Environment-Lib"></a>
## 1.1 - get fnplayerlib.jar
Please put fnplayerlib.jar to the /libs


![](https://github.com/fusion-next/Document_FNPlayer/blob/master/WeChat%E6%88%AA%E5%9C%96_20180919125854.png)

## 1.2 - FNVRVodeoView Initialization
### new FNVRVodeoView without url
``` java
public FNVRVideoView(Context context, int rtspMode);
```

**Example:**

``` java
FNVRVideoView mVrView = new FNVRVideoView(context, 
rtspTransport != null 
&& rtspTransport.equals("tcp") ? 
FNVRVideoView.RTSP_MODE_TCP : FNVRVideoView.RTSP_MODE_UDP);
```

### new FNVRVodeoView with url
``` java
public FNVRVideoView(Context context, int rtspMode, String rtmpUrl)
```

**Example:**

``` java
FNVRVideoView mVrView = new FNVRVideoView(context, 
rtspTransport != null 
&& rtspTransport.equals("tcp") ? 
FNVRVideoView.RTSP_MODE_TCP : FNVRVideoView.RTSP_MODE_UDP, 
rtmpLink);
```
## 1.3 - FNVRVodeoView Settings
### Live Video Streaming Settings
Default is false, there is no video buffering while you set this value to true.
``` java
public void setLiveDecoding(boolean liveDecoding);
```

**Example:**
``` java
mVrView.setLiveDecoding(true);
```
### Hardware decoding Settings
Default is false, it only be supported that the version is late than android version JELLY_BEAN.
``` java
public void enableHardwareDecoding(boolean enable);
```

**Example:**
``` java
 if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN) {
                mVrView.setHardwareDecoding(true);
 }
```
### TCP Black view enable Settings
Default is false, display black view when the Video FPS is under the limitation of minimum VFPS
``` java
public void setTcpVideoDropFrameWithBlackView(boolean enable);
```

**Example:**
``` java
mVideoView.setTcpVideoDropFrameWithBlackView(true);
```

### TCP Black view parameters Settings
``` java
public void setTcpDropFrameParameters(int minimumVfps, int lowVfpsMaxCount, int checkVideoFpsInterval);
```
``` java
minimumVfps //the minimum limitation of VFPS
lowVfpsMaxCount //Hom many times that VFPS is under minimum limitation of VFPS continuously
checkVideoFpsInterval //How often check the VFPS
```
**Example:**
``` java
mVideoView.setTcpDropFrameParameters(0, 3, 500);  //Check the VFPS every 500ms and there is no frame 3 times in 1500ms, it will display the black view.
```
<a name="FNVRVideoView"></a>
## 2. Player Control - FNVRVideoView
FNVRVideoView handle the lifecycle of video view, play, pause, stop, destroy and etc. One FNVRVideoView object could control a player separately

### Video state parameters

``` java
    public static final int STATE_ERROR = -1;
    public static final int STATE_IDLE = 0;
    public static final int STATE_PREPARING = 1;
    public static final int STATE_PREPARED = 2;
    public static final int STATE_PLAYING = 3;
    public static final int STATE_PAUSED = 4;
    public static final int STATE_PLAYBACK_COMPLETED = 5;
```

<a name="FNVRVideoView-setSurfaceType"></a>
## 2.1 - setSurfaceType
Set size of video view 

``` java
// Could call in any thread 
public void setSurfaceType(int surfaceType);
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
<a name="FNVRVideoView-setOnFN360PlayerListener"></a>
## 2.2 - setOnFN360PlayerListener
Monitor the state of video view

``` java
// Could call in any thread 
public void setOnFN360PlayerListener(OnFN360PlayerListener listener);
```

|  Param   |                           Description                           |
| -------- | --------------------------------------------------------------- |
| listener | Instantiation [OnFN360PlayerListener](#OnFN360PlayerListener) |

**Example:**

``` java
OnFN360PlayerListener mFN360PlayerListener = new OnFN360PlayerListener() {
    // ...
});
// Could call in any thread 
mVrView.setOnFN360PlayerListener(mFN360PlayerListener );
```

<a name="FNVRVideoView-playWithPath"></a>
## 2.3 - play(String path)
Play the specific video 
``` java
// Could call in any thread 
public void play(String path);
```

<a name="FNVRVideoView-play"></a>
## 2.4 - play
Play the video
``` java
// Could call in any thread 
public void play();
```
<a name="FNVRVideoView-pause"></a>
## 2.5 - pause
Pause the video

``` java
// Could call in any thread 
public void pause();
```

<a name="FNVRVideoView-stop"></a>
## 2.6 - stop
Stop the video playing
``` java
// Could call in any thread 
public void stop();
```

<a name="FNVRVideoView-seekTo"></a>
## 2.7 - seekTo
Seek video to specific position

``` java
// Could call in any thread 
public void seekTo(long milliSecond);
```

**Example:**

``` java
        if (mVrView != null) {
            mVrView.seekTo(milliSecond);
        }
```

<a name="FNVRVideoView-destroy"></a>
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
        if (mVrView != null) {
            mVrView .destroy();
        }
    }
```

<a name="FNVRVideoView-getCurrentFrame"></a>
## 2.9 - getCurrentFrame
Get the current video frame

``` java
public boolean getCurrentFrame(Bitmap snapshot);
```

**Example:**

``` java
 if (mVrView != null) {
            byte[] data = null;
            int w = mVrView.getVideoWidth(), h = mVrView.getVideoHeight();
            if (w > 0 && h > 0) {
                Bitmap.Config conf = Bitmap.Config.ARGB_8888; // see other conf types
                Bitmap snapshot = Bitmap.createBitmap(w, h, conf); // this creates a MUTABLE bitmap
                boolean success = mVrView.getCurrentFrame(snapshot);

                if (success) {
                    ByteArrayOutputStream baos = new ByteArrayOutputStream();
                    snapshot.compress(Bitmap.CompressFormat.JPEG, 100, baos);
                    data = baos.toByteArray();
                }
            }
            return data != null ? data : new byte[0];
        }
```

<a name="OnFN360PlayerListener"></a>
## 3. Video state monitor - OnFN360PlayerListener

<a name="OnFN360PlayerListener-onPlaying"></a>
## 3.1 - onPlaying
Video player is in playing state

``` java
void onPlaying();
```

**Example:**

``` java
@Override
public void onPlaying() {
 // Video is playing, refresh UI to playing state
}
```

<a name="OnFN360PlayerListener-onTimeChange"></a>
## 3.2 - onTimeChange
Monitor the current position and duration of video 

``` java
void onTimeChange(long time, long length);
```

|  Param   |                                            Description                                             |    Note    |
| -------- | -------------------------------------------------------------------------------------------------- | ---------- |
| time | the current position of video |            |
| length | the duration of video                                                                                                                               |            |

**Example:**

``` java
  @Override
    public void onTimeChange(long time, long length) {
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

<a name="OnFN360PlayerListener-onPause"></a>
## 3.3 - onPause
Video player is in pause state.

``` java
 void onPause();
```

**Example:**

``` java
@Override
public void onPause() {
 // Video is paused, refresh UI to pause state
}
```

<a name="OnFN360PlayerListener-onStop"></a>
## 3.4 - onStop
Video player is in stop state.

``` java
void onStop();
```

**Example:**

``` java
@Override
public void onStop() {
 // Video is stopped, refresh UI to stop state
}
```

<a name="OnFN360PlayerListener-onCompletion"></a>
## 3.5 - onCompletion
Video is finished

``` java
void onCompletion();
```

**Example:**

``` java
@Override
public void onCompletion() {
 // Video is finished, refresh UI to completion state
}
```

<a name="OnFN360PlayerListener-onError"></a>
## 3.6 - onError
There is an error for video player

``` java
void onError();
```

**Example:**

``` java
@Override
public void onError() {
 // Video is error, refresh UI to error state
}
```

## 3.7 - onBlackView
Video FPS is under the minimum VFPS limitation and display the black view
``` java
void onBlackView(boolean isBlackView, float vfps);
```

**Example:**

``` java
@Override
public void onBlackView(boolean isBlackView, float vfps) {
 // Video FPS is under the minimum VFPS limitation and display the black view.
}
```

<a name="VRsettings"></a>
## 4. VR settings 
Change the VR display mode, interactive mode and projection mode.

<a name="VRsettings-switchDisplayMode"></a>
## 4.1 - switchDisplayMode
Switch VR Display Mode

``` java
public void switchDisplayMode(Activity activity, int mode);
```

|    mode|                            Description                                               |
| ------------------------- | ----------------------------------------------------------------- |
| DISPLAY_MODE_NORMAL       | Normal display mode, there is only one screen                     |                        
| DISPLAY_MODE_GLASS        | There are two screen, it is used for VR glasses                   |
| DISPLAY_MODE_SEGMENTATION | There are 4 screen                                                |

**Example:**

``` java
@Override
  if (mVrView != null) {
    if (mVrView .getVRLibrary() != null) {
        mVrView .getVRLibrary().switchDisplayMode(activity, MDVRLibrary.DISPLAY_MODE_NORMAL);
    }
  }
```

## 4.2 - switchProjectionMode
Switch VR projection Mode

``` java
public void switchProjectionMode(Activity activity, int mode);
```

|    mode|                            Description                            |
| ------------------------- | ----------------------------------------------------------------- |
| PROJECTION_MODE_SPHERE_BOTTOM| Dewarp video by one len and render to VR view with len direct to bottom|                                  
| PROJECTION_MODE_SPHERE_FRONT | Dewarp video by one len and render to VR view with len direct to front|    
| PROJECTION_MODE_SPHERE_UPPER | Dewarp video by one len and render to VR view with len direct to upper|    
| PROJECTION_MODE_SPHERE_FULL_BOTTOM| Dewarp video by two lens and render to VR view with len direct to  bottom|                        
| PROJECTION_MODE_SPHERE_FULL_FRONT| Dewarp video by two lens and render to VR view with len direct to  front|                        
| PROJECTION_MODE_SPHERE_FULL_UPPER| Dewarp video by two lens and render to VR view with len direct to  upper|                        
| PROJECTION_MODE_SPHERE_BALL_BOTTOM| Dewarp video and render to ball view with len direct to bottom|                                            
| PROJECTION_MODE_SPHERE_BALL_FRONT| Dewarp video and render to ball view with len direct to front|    
| PROJECTION_MODE_SPHERE_BALL_UPPER| Dewarp video and render to ball view with len direct to upper|    
| PROJECTION_MODE_DOME230| Fisheyes video and render to VR view with len direct to bottom|                        
| PROJECTION_MODE_DOME_FRONT|  Fisheyes video and render to VR view with len direct to front|  
| PROJECTION_MODE_DOME230_UPPER|  Fisheyes video and render to VR view with len direct to upper|  
| PROJECTION_MODE_DOME_BALL_BOTTOM| Fisheyes video and render to ball view with len direct to bottom|                         
| PROJECTION_MODE_DOME_BALL_FRONT| Fisheyes video and render to ball view with len direct to front|  
| PROJECTION_MODE_DOME_BALL_UPPER| Fisheyes video and render to ball view with len direct to upper|  
| PROJECTION_MODE_PLANE_FIT| Display the original video                     |                        
| PROJECTION_MODE_PLANE_CROP| Display the original video and crop to screen size                  |
| PROJECTION_MODE_PLANE_FULL| Display the original video and fit to screen size                |                                    
| PROJECTION_MODE_ASTEROID| Dewarp video and render to asteroid mode                     |                        
| PROJECTION_MODE_SPHERE_UPPER_UPSIDEDOWN| (Winplus mode)Dewarp video by one len and render to VR view with len direct to upper                  |
| PROJECTION_MODE_SPHERE_BOTTOM_UPSIDEDOWN| (Winplus mode)Dewarp video by one len and render to VR view with len direct to bottom                |                                    
| PROJECTION_MODE_SPHERE_FRONT_UPSIDEDOWN| (Winplus mode)Dewarp video by one len and render to VR view with len direct to front                |

**Example:**
``` java
@Override
  if (mVrView != null) {
            if (mVrView .getVRLibrary() != null) {
                mVrView .getVRLibrary().switchProjectionMode(activity, MDVRLibrary.PROJECTION_MODE_ASTEROID);
            }
  }
```

<a name="VRsettings-switchInteractiveMode"></a>
## 4.3 - switchInteractiveMode
Switch VR Interactive Mode

``` java
public void switchInteractiveMode(Activity activity, int mode);
```

|    mode|                            Description                                               |
| ------------------------- | ----------------------------------------------------------------- |
| INTERACTIVE_MODE_MOTION| Control VR view by G-Sensor                                          |                        
| INTERACTIVE_MODE_TOUCH|  Control VR view by touch screen                                      |
| INTERACTIVE_MODE_MOTION_WITH_TOUCH|  Control VR view by touch screen and G-sensor             |                       
  
**Example:**

``` java
@Override
  if (mVrView != null) {
    if (mVrView .getVRLibrary() != null) {
        mVrView .getVRLibrary().switchInteractiveMode(activity, MDVRLibrary.INTERACTIVE_MODE_MOTION);
    }
  }
```
