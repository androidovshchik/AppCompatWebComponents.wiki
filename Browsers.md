## Usage
In xml
```
<androidovshchik.webcomponents.AppCompatWebView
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

Shared version also requires one danger permission

`<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />`
### ABIs
- armeabi-v7a
- arm64-v8a
- x86
- x86_64

**Lite version doesn't support 64-bit architecture!**

```
libs
├── arm64-v8a
│   ├── 41075c98c5ccccee820b041759f561ff libxwalkcore.so
│   └── f9cdf524f2fc62ca13c5f87426348ff5 libxwalkdummy.so
├── x86_64
│   ├── 67590985f8091aeb6be37ef388b564a3 libxwalkcore.so
└── └── 8b51cf73730e16d6071cbd1189c37d10 libxwalkdummy.so
```
You can verify md5 sums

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