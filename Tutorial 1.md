# Prerequisites

Eclipse is used as an IDE. 

The minimal API level is Android version 2.2.x (API Level 8). 

The tutorial expects you to know about basic concepts in Android, but also enhanced concepts as [services](http://developer.android.com/guide/components/services.html), [broadcast receivers](http://developer.android.com/reference/android/content/BroadcastReceiver.html).

The complete code is available at the [examples repository](https://github.com/chaski-framework/examples).

# Purpose

This tutorial sketches how to programatically deploy a Wi-Fi access point by the use of the Chaski framework. 

The developed example application also tracks when devices connect to your access point. 

#API

Preliminary have a look at the [IChaskiService]() interaface and [ChaskiConstants](b) classes.

# Setup

Create an Android project. 

Download the [chaskiapi.jar](x) binary and add it into the **libs** folder of your Android project.

# Layout

The screenshot below depicts the minimalistic UI. The app contains one toggle button to enable/disable an access point, and a button to update the network name (SSID).

![UI of ChaskiApExample](https://github.com/chaski-framework/chaski-framework.github.io/blob/master/images/chaskiApExample.png)

[Here](a) you find the corresponding layout file. 

# Manifest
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

To enable a Wi-Fi access point we need to call the **enableAp** method requiring as method parameters the definition of a network name and a password. Note that the password must have a length of eight characters. The network name (SSID) is prefixed with a "*#%" identifier, which we will exploit in [second tutorial](https://github.com/chaski-framework/chaski/wiki/Tutorial-2). 

```
mChaskiService.enableAp("*#%Chaski","12345678");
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

All the rest of the code to setup the UI, generate a random SSID, and more is contained in this [class file](xyz).

# Explore

Run your first Android app using the Chaski framework. 

Play a bit around with the app to explore the feasibility. 

Try to connect with another device (smartphone, tablet, or laptop). 

Or, go ahead and extend the code. 

# Problems

* Check the permissions in the Android manifest
* Check if you have registered correctly to the broadcast receivers TBD put anchor to section
* Anything else, which you could please extend the list for. Thanks :)