!!! This site is under construction !!!

# How to Programatically Deploy a Wi-Fi Access Point with Chaski

## Purpose

This tutorial sketches how to build a Chaski-based app in order: 

* To enable/disable a Wi-Fi access point, and 
* To track for clients of your access point.

Eclipse is used as an IDE. 

The tutorial expects you to know about basic concepts in Android, but also enhanced concepts as [services](a), [broadcast receivers](br).

The complete code is available at the [examples repository](https://github.com/chaski-framework/examples).

## Setup

Create an Android project. 

Download the [chaskiapi.jar](x) binary and add it into the **libs** folder of your Android project.

## Layout

The screenshot below depicts the minimalistic UI. 

TBD Image

[Here](a) you find the corresponding layout file. 

## Manifest
In Android using certain system services requires permissions; see [here](http://developer.android.com/reference/android/Manifest.permission.html) for the complete list of permissions.

For this example we need to add the following permissions to your manifest (manifest.xml):

```    
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE"/>
    <uses-permission android:name="android.permission.CHANGE_WIFI_MULTICAST_STATE" />
    <uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
    <uses-permission android:name="android.permission.CHANGE_CONFIGURATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.WRITE_SETTINGS" />
```

Then, add the [service](http://developer.android.com/guide/topics/manifest/service-element.html) element to the manifest that refers to the Chaski service.

```
<service android:name="chaski.api.ChaskiService" android:label="ChaskiService"></service>
```

## Code

### Service Connection

```
private ServiceConnection chaskiServiceConnection = new ServiceConnection() {

		@Override
		public void onServiceConnected(ComponentName name, IBinder binder) {
			
			mBoundToChaskiService = true;
			
			Log.d(TAG, "Chaski service has been bound");
			            
            mChaskiService = ((ChaskiService.MyBinder)binder).getService();
            
            mToggleButtonAp.setEnabled(true);
		}
		@Override
		public void onServiceDisconnected(ComponentName name) {
			
			 Log.d(TAG, "Chaski service has been unbound");
			
			 mToggleButtonAp.setEnabled(false);
			
			 mBoundToChaskiService = false;
			   
		}	
			
	};
```

### Bind to Chaski Service

```
Intent serviceIntent=new Intent(); 
			serviceIntent.setClass(this, ChaskiService.class);
			
			bindService(serviceIntent, chaskiServiceConnection, Context.BIND_AUTO_CREATE);
```

### Enable/Disable the Access Point

### Listen for Clients

### Trace Chaski Events
# Explore

Run your first Android app using the Chaski framework. 

Play a bit around with the app to explore the feasibility. 

Try to connect with another device (smartphone, tablet, or laptop). 

Or, go ahead and extend the code. 

# Problems

* Check the permissions in the Android manifest
* Check if you have registered correctly to the broadcast receivers TBD put anchor to section
* Anything else, which you could please extend the list for. Thanks :)