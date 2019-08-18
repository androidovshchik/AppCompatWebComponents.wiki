## Usage
In xml
```
<?xml version="1.0" encoding="utf-8"?>
<androidovshchik.webcomponents.AppCompatWebView xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/webView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"/>
```
```
splits {
    abi {
        enable true
        reset()
        include "armeabi-v7a", "arm64-v8a", "x86", "x86_64"
        universalApk false
    }
}
```
## Native
### Requires
**Min api 14**
### ABIs
- armeabi-v7a
- arm64-v8a
- x86
- x86_64
## Crosswalk
> As of February 2017 Intel ceased to actively support the project

### Requires
**Min api 14** for lite version

**Min api 16** for core and shared versions
### ABIs
- armeabi-v7a
- arm64-v8a
- x86
- x86_64

**Lite version doesn't support 64-bit architecture**
## Gecko

### Requires
**Min api 21**
### ABIs
- armeabi-v7a
- arm64-v8a
- x86
- x86_64
## Servo
Currently unavailable