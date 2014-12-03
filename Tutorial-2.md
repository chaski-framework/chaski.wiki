# Prerequisites

Eclipse is used as an IDE. 

The minimal API level is Android version 2.2.x (API Level 8). 

The tutorial expects you to know about enhanced concepts in Android as [services](http://developer.android.com/guide/components/services.html), [broadcast receivers](http://developer.android.com/reference/android/content/BroadcastReceiver.html).

The complete code is available in the **ChaskiClientExample** at the [examples repository](https://github.com/chaski-framework/examples).

# Purpose

This tutorial demonstrates how to connect to a Wi-Fi access point by the use of the Chaski framework. 

#API

Preliminary have a look at the [IChaskiService](https://github.com/chaski-framework/chaski-framework.github.io/blob/master/doc/chaski/api/IChaskiService.html) interaface and [ChaskiConstants](https://github.com/chaski-framework/chaski-framework.github.io/blob/master/doc/chaski/api/ChaskiConstants.html) classes.

# Setup

Create an Android project. 

Download the **chaskiapi.jar** binary from [here](https://github.com/chaski-framework/chaski-framework.github.io/tree/master/binaries) and add it into the **libs** folder of your Android project.

# Layout

The screenshot below depicts the minimalistic UI. The app contains one button to connect to a Wi-Fi access point and another button to disconnect from it.

![UI of ChaskiApExample](https://github.com/chaski-framework/chaski-framework.github.io/blob/master/images/scanningForAps.png)

When your phone connected to a Wi-Fi network, it shows the name of the network (SSID) and the IP address which was assigned to your device.

![UI of ChaskiApExample](https://github.com/chaski-framework/chaski-framework.github.io/blob/master/images/connectedToAp.png)

[Here](https://github.com/chaski-framework/examples/blob/master/ChaskiClientExample/res/layout/activity_chaski_client.xml) you find the corresponding layout file. 

# Manifest
In Android using certain system services requires permissions; see [the Android documentation](http://developer.android.com/reference/android/Manifest.permission.html) for the complete list of permissions.

For this example we need to add the following permissions to your manifest (manifest.xml):

```
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE"/>
<uses-permission android:name="android.permission.CHANGE_CONFIGURATION" />
<uses-permission android:name="android.permission.INTERNET"/>
```

Then, add the [service](http://developer.android.com/guide/topics/manifest/service-element.html) element to the manifest to refer to the Chaski service.

```
<service android:name="chaski.api.ChaskiService" android:label="ChaskiService"></service>
```

As it is recommend to declare which hardware and/or software feature an application is using, add above the permissions the following line. 

```
<uses-feature android:name="android.hardware.wifi" />
```

# Code

## Bind to the Chaski Service

We bind to the Chaski service via the [ServiceConnection interface](http://developer.android.com/reference/android/content/ServiceConnection.html).

```
private ServiceConnection conn = new ServiceConnection() {

		@Override
		public void onServiceConnected(ComponentName name, IBinder binder) {

			mChaskiService = ((ChaskiService.MyBinder) binder).getService();
			Log.d(TAG, "Chaski service has been bound");
			mBoundToChaskiService = true;
		}

		@Override
		public void onServiceDisconnected(ComponentName name) {
			Log.d(TAG, "Chaski service has been unbound");
			mBoundToChaskiService = false;

		}

	};
```

To finally bind to the Chaski service, we also add these lines in the **onCreate** method.

```
Intent serviceIntent=new Intent(); 
serviceIntent.setClass(this, ChaskiService.class);
bindService(serviceIntent, conn, Context.BIND_AUTO_CREATE);
```

## Connect to an Access Point

This example scans the environment for Wi-Fi network containing a certain prefix ("*#%") inside the SSID. 
To connect to a Wi-Fi network you need to add two parameters to the **connectToAp** method. Note that the password must have a length of eight characters. 

```
mChaskiService.connectToAp(apSSIDWithBestSignal, "chaskiGo");
```

And to disconnect from a Wi-Fi network, in our case when clicking the disconnect button, we simply call.

```
mChaskiService.disconnectFromAp();
```

## Trace Chaski Events

In order to be notified about access point or client(s) related events, we need to register for those via a broadcast receiver.

```
IntentFilter chaskiFilter = new IntentFilter();
chaskiFilter.addAction(WifiManager.WIFI_STATE_CHANGED_ACTION);
chaskiFilter.addAction(WifiManager.SCAN_RESULTS_AVAILABLE_ACTION);
chaskiFilter.addAction(ChaskiConstants.CONNECTION_STATE_ACTION);
registerReceiver(mBroadcastReceiver, chaskiFilter);	
```
## Handle events accordingly...
```
final BroadcastReceiver mBroadcastReceiver = new BroadcastReceiver() {

	@Override
	public void onReceive(Context context, Intent intent) {
             
		 if(intent.getAction().equals(WifiManager.WIFI_STATE_CHANGED_ACTION)){
			
			int wifiState = intent.getIntExtra(WifiManager.EXTRA_WIFI_STATE, WifiManager.WIFI_STATE_UNKNOWN);

			handleWifiStateChanged(wifiState);
			}
			 
			 
		if(intent.getAction().equals(WifiManager.SCAN_RESULTS_AVAILABLE_ACTION)){
				    		
			if (mConnFlag){
			        handleScanResult();
			     }
		}
			 
			  
		if(intent.getAction().equals(ChaskiConstants.CONNECTION_STATE_ACTION)){
			    	
		    int connectionState = intent.getIntExtra(ChaskiConstants.CONNECTION_STATE , ChaskiConstants.CONNECTION_ERROR_STATE );
			    	
			String ssid = intent.getStringExtra(ChaskiConstants.KEY_SSID);
			    	
			String ipAddress = intent.getStringExtra(ChaskiConstants.KEY_IP_ADDRESS);
			    	
			handleConnectionStateChanged(connectionState, ssid, ipAddress);
			    	
			}
		}
	};
```

##Remaining Code

All the rest of the code to setup the UI, handle the broadcasted events, and more is contained in the main activity called **ChaskiClientActivity.java** and the related files inside the [ChaskiClientExample project](https://github.com/chaski-framework/examples/tree/master/ChaskiClientExample).

# Explore

Run your Android app using the Chaski framework. 

Play a bit around with the app to explore its feasibility. 

Try to connect with your device (smartphone, tablet, or laptop) to an access point, for example, with the app developed in [tutorial 1](https://github.com/chaski-framework/chaski/wiki/Tutorial-1) . 

# Problems

* Check the permissions in the Android manifest
* Check if you have registered correctly to the broadcast receivers
* Anything else; please extend the list for this. Thanks :-)