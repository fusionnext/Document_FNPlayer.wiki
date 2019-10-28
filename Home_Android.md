# Android Player Introduction

<a name="Environment"></a>
## 1. Player Preparation

<a name="Environment-Lib"></a>
## 1.1 - get fnplayerlib.jar
Please put fnplayerlib.jar to the /libs


![](https://github.com/fusion-next/Document_FNPlayer/blob/master/WeChat%E6%88%AA%E5%9C%96_20180919125854.png)

## 1.2 - FNVideoView Initialization
### new FNVideoView without url
``` java
public FNVideoView(Context context, boolean live);
```

**Example:**

``` java
FNVideoView mVideoView = new FNVideoView(context, true);
```

## 1.3 - FNVideoView Settings
### Live Video Streaming Settings
Default is false, there is no video buffering while you set this value to true.
``` java
public void setLiveVideo(boolean live);
```

**Example:**
``` java
mVideoView.setLiveVideo(true);
```
### Hardware decoding Settings
Default is false, it only be supported that the version is late than android version JELLY_BEAN.
``` java
public void setHardwareDecoding(boolean hwDecoding);
```

**Example:**
``` java
 if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN) {
                mVideoView.setHardwareDecoding(true);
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
minimumVfps //the minimum limitation of VFPS
lowVfpsMaxCount //Hom many times that VFPS is under minimum limitation of VFPS continuously
checkVideoFpsInterval //How often check the VFPS
```
``` java
public void setTcpDropFrameParameters(int minimumVfps, int lowVfpsMaxCount, int checkVideoFpsInterval);
```

**Example:**
``` java
mVideoView.setTcpDropFrameParameters(0, 3, 500);  //Check the VFPS every 500ms and there is no frame 3 times in 1500ms, it will display the black view.
```
<a name="FNVideoView "></a>
## 2. Player Control - FNVideoView 
FNVideoView handle the lifecycle of video view, play, pause, stop, destroy and etc. One FNVideoView object could control a player separately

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

<a name="FNVideoView-setSurfaceType"></a>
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
<a name="OnFNVideoViewListener-onError"></a>
## 3.7 - onBlackView
Video FPS is under the minimum VFPS limitation and display the black view
``` java
void onBlackView(FNVideoView fnVideoView, boolean isBlackView, float vfps);
```

**Example:**

``` java
@Override
public void onBlackView(FNVideoView fnVideoView, boolean isBlackView, float vfps) {
 // Video FPS is under the minimum VFPS limitation and display the black view.
}
```
