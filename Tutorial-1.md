# Prerequisites

The minimal API level is Android version 2.2.x (API Level 8). 

The tutorial expects you to know about enhanced concepts in Android as [services](http://developer.android.com/guide/components/services.html), [broadcast receivers](http://developer.android.com/reference/android/content/BroadcastReceiver.html).

The complete code is available in the **ChaskiApExample** at the [examples repository](https://github.com/chaski-framework/examples).

# Purpose

This tutorial explains how to programatically deploy a Wi-Fi access point by the use of the Chaski framework. 

The developed example application also tracks when devices connect to your access point. 

#API

Preliminary have a look at the [IChaskiService](https://github.com/chaski-framework/chaski-framework.github.io/blob/master/doc/chaski/api/IChaskiService.html) interaface and [ChaskiConstants](https://github.com/chaski-framework/chaski-framework.github.io/blob/master/doc/chaski/api/ChaskiConstants.html) classes.

# Setup

Create an Android project. 

Download the **chaskiapi.jar** binary from [here](https://github.com/chaski-framework/chaski-framework.github.io/tree/master/binaries) and add it into the **libs** folder of your Android project.

# Layout

The screenshot below depicts the minimalistic UI. The app contains one toggle button to enable/disable an access point, and a button to update the network name (SSID).

![UI of ChaskiApExample](https://github.com/chaski-framework/chaski-framework.github.io/blob/master/images/chaskiApExample.png)

[Here](https://raw.githubusercontent.com/chaski-framework/examples/master/ChaskiApExample/res/layout/activity_chaski_ap.xml) you find the corresponding layout file. 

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

To finally bind to the Chaski service, we also add these lines in the **onCreate** method.

```
Intent serviceIntent=new Intent(); 
serviceIntent.setClass(this, ChaskiService.class);
bindService(serviceIntent, chaskiServiceConnection, Context.BIND_AUTO_CREATE);
```

## Enable/Disable the Access Point

To enable a Wi-Fi access point we need to call the **enableAp** method requiring as method parameters the definition of a network name, called SSID, and a password. Note that the password must have a length of eight characters. The SSID is prefixed with a "*#%" identifier, which we will exploited in [tutorial 2](https://github.com/chaski-framework/chaski/wiki/Tutorial-2). 

```
mChaskiService.enableAp("*#%Chaski","chaskiGo");
```

And to disable the access point simply call.

```
mChaskiService.disableAp();
```

## Trace Chaski Events

In order to be notified about access point or client(s) related events, we need to register for those via a broadcast receiver.

```
IntentFilter chaskiFilter = new IntentFilter();
chaskiFilter.addAction(ChaskiConstants.AP_STATE_ACTION);
chaskiFilter.addAction(ChaskiConstants.CLIENTS_STATE_ACTION);
registerReceiver(mBroadcastReceiver, chaskiFilter);
Log.d(TAG, "Registered broadcast receiver.");
```
## Handle events accordingly...
```
final BroadcastReceiver mBroadcastReceiver = new BroadcastReceiver() {

	@Override
	public void onReceive(Context context, Intent intent) {
		if (intent.getAction().equals(ChaskiConstants.AP_STATE_ACTION)) {
			int currentStateAp = intent.getIntExtra(
						ChaskiConstants.AP_STATE,
						ChaskiConstants.CONNECTION_ERROR_STATE);

			handleApStateChanged(currentStateAp);
		}

		// Getting the number of connected clients and their IP
		if (intent.getAction().equals(ChaskiConstants.CLIENTS_STATE_ACTION)) {
			if (intent
					.hasExtra(ChaskiConstants.KEY_STRING_ARRAY_OF_CLIENTS)) {
						String operationString = intent
								.getStringExtra(ChaskiConstants.KEY_OPERATION_STRING);
				Log.d(TAG, "operation String: " + operationString);
				String[] clients = intent
						.getStringArrayExtra(ChaskiConstants.KEY_STRING_ARRAY_OF_CLIENTS);
				handleClientsStateActionChanged(clients);
			}
		}
	}
};
```

##Remaining Code

All the rest of the code to setup the UI, generate a random SSID, and more is contained in the main activity called  **ChaskiApActivity.java** and the related files in the [ChaskiApExample project](https://github.com/chaski-framework/examples/tree/master/ChaskiApExample).

Note: To retrieve the "actual" number of clients or the actual list of IP addresses of clients, Chaski offers two methods **triggerNumberOfClients** and **triggerIpAddressesOfValidClients**. Technically Chaski fetches the IP addresses that are registered in the ARP cache and pings each address. After that only the IP addresses of reachable clients are broadcasted; by this obsolete clients, i.e. IP addresses present in the ARP cache, but not responding, are filtered.  

# Explore

Run your first Android app using the Chaski framework. 

Play a bit around with the app to explore the feasibility. 

Try to connect with another device (smartphone, tablet, or laptop) to your access point. 

# Problems

* Check the permissions in the Android manifest
* Check if you have registered correctly to the broadcast receivers
* Anything else; please extend the list for this. Thanks :-)