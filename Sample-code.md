# Project Setup

### 1.  Create new android project.

### 2.  Gradle setting

#### build.gradle (Project)

```
allprojects {
   	repositories {
   		maven {
   			url "https://oss.sonatype.org/content/repositories/snapshots/"
   		}
   		maven {
   			url "http://google.bintray.com/googlevr"
   		}
   		maven {
   			url "https://jitpack.io"
   		}
   	}
}
```

#### build.gradle(App)   

```
android {
	...
	packagingOptions {
		exclude 'lib/x86/libgvr.so'
		pickFirst 'lib/*/libc++_shared.so'
		pickFirst 'lib/*/libgnustl_shared.so'
		if (!project.hasProperty("ARM64")) {
			exclude 'lib/arm64-v8a/*.so'
		} else {
			exclude 'lib/armeabi-v7a/*.so'
		}
	}
}
   
ext.gearvrfVersion='4.0.1-SNAPSHOT'
project.ext.daydreamVersion = '1.130.0'
project.ext.jomlVersion = "1.9.3-SNAPSHOT"
project.ext.gsonVersion = '2.8.2'
   
dependencies {
	implementation "com.google.code.gson:gson:$gsonVersion"
	implementation "org.joml:joml-android:${jomlVersion}"
	implementation "org.gearvrf:framework:$gearvrfVersion"
	implementation "org.gearvrf:backend_daydream:$gearvrfVersion"
	implementation "org.gearvrf:backend_oculus:$gearvrfVersion"
	implementation "com.google.vr:sdk-base:$daydreamVersion"
	implementation "com.google.vr:sdk-controller:$daydreamVersion"
	implementation 'com.github.GC-RESPECT:RESPECT:1.0.0'
}
```

### 3.  Manifest setting

#### Add permissions

```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission android:name="android.permission.INTERNET"/>
```

#### Modify application tag

```xml
<application
             ...
             android:theme="@style/GVRfAppTheme">
    <meta-data android:name="com.samsung.android.vr.application.mode" android:value="vr_only"/>
    <activity android:name=".YourActivityName"
              android:launchMode="singleTask"
              android:screenOrientation="landscape"
              android:enableVrMode="@string/gvr_vr_mode_component"
              android:resizeableActivity="false"
              android:label="@string/app_name">
        <intent-filter>
            <action android:name="android.intent.action.MAIN"/>
            <action android:name="android.intent.action.VIEW"/>
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
</application>
```

### 4. Asset setting

#### Create new Android Resource directory named assets

#### Create new resource file in assets named gvr.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!--
 /* Copyright 2015 Samsung Electronics Co., LTD
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
-->


<!--
 This is a configuration file with default settings. You can assume that using this
 one will receive the same effect as gvr_note4_empty.xml.
-->

<lens name="N4">
	<vr-app-settings
		framebufferPixelsHigh="DEFAULT"
		framebufferPixelsWide="DEFAULT"
		showLoadingIcon="true"
		useProtectedFramebuffer="false"
		useSrgbFramebuffer="false">
		
		<mono-mode-parms
			monoFullScreen="false"
			monoMode="false"/>
		
		<mode-parms
			allowPowerSave="true"
			resetWindowFullScreen="true"/>
		
		<performance-parms
			cpuLevel="1"
			gpuLevel="1"/>
		
		<eye-buffer-parms
			colorFormat="COLOR_8888"
			depthFormat="DEPTH_24"
			fov-y="DEFAULT"
			multiSamples="2"
			resolutionWidth="DEFAULT"
			resolutionHeight="DEFAULT"
			resolveDepth="false"/>
			
		<head-model-parms
			eyeHeight="DEFAULT"
			headModelDepth="DEFAULT"
			headModelHeight="DEFAULT"
			interpupillaryDistance="DEFAULT"/>
	</vr-app-settings>
</lens>
```

### You must OSIG key in assets folder!!! Please generate Oculus Signature for your device. [Generate OSIG key](https://dashboard.oculus.com/tools/osig-generator/)

# Activity setup

### 1. Create new activity

### 2. Activity extends GVRActivity

```java
class YourActivity extends GVRActivity {
	// Your code...
}
```

### 3. Override onCreate, onResume, and onPause methods

### 4. Load RespectPlayer object and set Player to Main

```java
RespectPlayer mPlayer;

@Override
protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
	
	mPlayer = new RespectPlayer(this, "YOUR_VIDEO_PATH");
	setMain(mPlayer);
}

@Override
protected void onResume() {
	super.onResume();
	
	mPlayer.onResume();
}

@Override
protected void onPause() {
	super.onPause();
	
	mPlayer.onPause();
}
```

### 5. Run the application
