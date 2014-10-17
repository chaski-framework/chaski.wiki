!!! This site is under construction !!!

# How to Programatically Deploy a Wi-Fi Access Point with Chaski

**Table of Contents**

[Purpose](https://github.com/chaski-framework/chaski/wiki/Tutorial-1#purpose)

&nbsp;&nbsp;&nbsp;&nbsp;[Manifest](https://github.com/chaski-framework/chaski/wiki/Tutorial-1#manifest)

&nbsp;&nbsp;&nbsp;&nbsp;[Layout](https://github.com/chaski-framework/chaski/wiki/Tutorial-1#layout)

&nbsp;&nbsp;&nbsp;&nbsp;[Code](https://github.com/chaski-framework/chaski/wiki/Tutorial-1#code)

[Validate Implementation](https://github.com/chaski-framework/chaski/wiki/Tutorial-1#validate-implementation)

[Problems](https://github.com/chaski-framework/chaski/wiki/Tutorial-1#problems)

## Purpose

This tutorial sketches how to build a Chaski-based app in order: 

* To enable/disable a Wi-Fi access point, and 
* To track for clients of your access point.

This tutorial assumes you are using Eclipse as your IDE. 

The complete code is available in the ChaskiApExample project at the [examples repository](https://github.com/chaski-framework/examples).

## Setup

Create an Android project. 

Add the binary, i.e. [chaskiapi.lib](x), into the libs folder of your Android project.

## Layout

The UI is quite minimalistic to serve the purpose. 

TBD Image

[Here](a) you find the corresponding layout file. 

## Manifest
Add the following permissions to the manifest.xml file of your project:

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

Add [services](http://developer.android.com/guide/topics/manifest/service-element.html) to the manifest file.

```
<service android:name="chaski.api.ChaskiService" android:label="ChaskiService"></service>
```

## Code

In your activity class define the [broadcast receiver](http://developer.android.com/reference/android/content/BroadcastReceiver.html). Broadcast receivers are used to receive events that are announced by system or other components (like services or other applications). The onReceive() method is called when the BroadcastReceiver is receiving an Intent broadcast. We override onReceive() method to handle different actions based on the broadcast which is received from the [WifiManager](http://developer.android.com/reference/android/net/wifi/WifiManager.html) class or the Chaski Service TBD put link.    

```
final BroadcastReceiver mBroadcastReceiver = new BroadcastReceiver() {

		@Override
		public void onReceive(Context context, Intent intent) {
			
						
			if(intent.getAction().equals(ChaskiConstants.BEACON_STATE_ACTION )){
			
			   int currentStateBeacon = intent.getIntExtra(ChaskiConstants.BEACON_STATE, ChaskiConstants.CONNECTION_ERROR_STATE );
			
			   
			   handleBeaconStateChanged(currentStateBeacon);
			 }  		    
		    
		  // Getting the number of connected clients and their IP	    
           if(intent.getAction().equals(ChaskiConstants.CLIENTS_STATE_ACTION)){
        	   if(intent.hasExtra(ChaskiConstants.KEY_STRING_ARRAY_OF_CLIENTS)){
				
        		String operationString = intent.getStringExtra(ChaskiConstants.KEY_OPERATION_STRING);
        		Log.d(TAG, "operation String: " + operationString);
        		   
				String [] clients = intent.getStringArrayExtra(ChaskiConstants.KEY_STRING_ARRAY_OF_CLIENTS);
				
				handleClientsStateActionChanged(clients);
			
				}	
			}
		
		}
		
	};
```

In the handleBeaconStateChanged method, we show the beacon status whether it is ENABLED or DISABELED in the corresponding text view. We check if the beacon is disabled, the update button should be disabled too, because there is no beacon available that you want to update it. Thus, when the beacon is enabled, the update button should be enabled in case you want to update the SSID of the beacon, i.e. a randomly chosen number (2 digits) will be part of the SSID.

```
protected void handleBeaconStateChanged(int currentBeaconState) {
             
        if(currentBeaconState==ChaskiConstants.BEACON_STATE_DISABLED){
                 
                Log.d(TAG, "Beacon is disabled");
                 mTextViewBeaconStatus.setText("Beacon is Disabled");
                      
                 // when the beacon is disabled, the update button should be disabled too               
                 mButtonUpdate.setEnabled(false);
                }
             
            else if(currentBeaconState==ChaskiConstants.BEACON_STATE_ENABLED){
                 
                Log.d(TAG, "Beacon is enabled");
                mTextViewBeaconStatus.setText("Beacon is Enabled");
                 
                 mButtonUpdate.setEnabled(true);
            }  
        }
```
In the handleClientsStateActionChanged method we query the actual number of Wi-Fi clients. 
```
protected void handleClientsStateActionChanged(String[] clients) {
		
		// Displaying the number of connected clients
		mTextViewNumberOfClients.setText(String.valueOf(clients.length));
		
		String values = "";
		
		if(clients.length>0){
			
			for(int i=0; i<clients.length; i++){
				values += clients[i];
				
				if(i< (clients.length-1) ){
					values += ";" ;
				}
			}			
			
		} 
		else{
			values = NOT_APPLICABLE;
		}
		 
		// Displaying the IP of connected clients 
		mTextViewIPaddressesOfClients.setText(values);
		
	}
```

First we need to bind to the Chaski service using the ServiceConnnection interface TBD link.
```
private WifiManager mWifiManager; 
   
private ChaskiService mChaskiService;

private boolean mBoundToChaskiService;

private ServiceConnection conn= new ServiceConnection() {

		@Override
		public void onServiceConnected(ComponentName name, IBinder binder) {
			
			mBoundToChaskiService = true;
			
			Log.d(TAG, "Chaski service has been bound");
			            
            mChaskiService = ((ChaskiService.MyBinder)binder).getService();
            
            mToggleButtonBeacon.setEnabled(true);
		}
		@Override
		public void onServiceDisconnected(ComponentName name) {
			
			 Log.d(TAG, "Chaski service has been unbound");
			
			 mToggleButtonBeacon.setEnabled(false);
			
			 mBoundToChaskiService = false;
			   
		}	
			
	};
```
We also need to add code in the onCreate method
```
@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_chaski_beacon);

        // Getting the WiFi Services
        mWifiManager=(WifiManager)getSystemService(Context.WIFI_SERVICE);
         
	    // The following code checks the Chaski service is running or not! if not, it starts the service
        initChaskiService();	
        
        registerReceivers();
		
	    initGUI();  

	}
```
Then we dynamically register the broadcast receiver. This can be accomplished via the Android manifest file or at runtime via the Context.registerReceiver(). In this tutorial we do the latter approach. 

```
private void registerReceivers() {
		IntentFilter mChaskiBeaconStateFilter = new IntentFilter(ChaskiConstants.BEACON_STATE_ACTION);
        registerReceiver(mBroadcastReceiver, mChaskiBeaconStateFilter);
        
        IntentFilter mChaskiClientStateFilter = new IntentFilter(ChaskiConstants. CLIENTS_STATE_ACTION);
        registerReceiver(mBroadcastReceiver, mChaskiClientStateFilter);
	        
		Log.d(TAG, "Registered broadcast receiver.");
	}
```
Before, closing the application we have to unregister the broadcast receiver and also unbind from the Chaski service.
```
 @Override
	public void onBackPressed() {
		
		unregisterReceiver(mBroadcastReceiver);
	   	Log.d(TAG, "Unregistered broadcast receiver.");
		
	   	try {
	   		if(mChaskiService.isBeaconEnabled()){
	   			mChaskiService.disableBeacon();
	   		}
			
		} catch (RemoteException e) {
			e.printStackTrace();
		} 
		
		if (mBoundToChaskiService) {
	            unbindService(conn);
	            mBoundToChaskiService = false;
	    }
		
		super.onBackPressed();
	}
```
Last but not least we need to add the code related to UI elements.
```
 private void initGUI() {
	 		
	    	mToggleButtonBeacon = (ToggleButton)findViewById(R.id.toggleButton);
	    	mButtonUpdate = (Button) findViewById(R.id.bUpdate);
	    	
	    	mTextViewBeaconStatus = (TextView)findViewById(R.id.tvBeaconStatus);
	    	mTextViewBeaconSSID = (TextView)findViewById(R.id.tvBeaconSSID);
	    	mTextViewNumberOfClients = (TextView)findViewById(R.id.tvNumberofClients);
	    	mTextViewIPaddressesOfClients = (TextView)findViewById(R.id.tvIPaddressesOfCLients);	    		    	
 
	    	if(mBoundToChaskiService){
	    		mToggleButtonBeacon.setEnabled(true);
	    	}

	    	mButtonUpdate.setOnClickListener(new OnClickListener() {
				
				@Override
				public void onClick(View v) {
	
				//enable beacon with another SSID
		    	     String updateRandomStr = generateRandomSuffix();
			    		 			    	
			    	final String ssid = PREFIX + updateRandomStr; 
			    	
			    	//The current AP will be disabled and a new one using the updated SSID will be deployed			    	
			    	Log.d(TAG, "Will deploy new hotspot with " + ssid);
			    	
			    	try {
						mChaskiService.enableBeacon(ssid,PASSWORD);
						
						//disable as long notification is not received
						mToggleButtonBeacon.setEnabled(false);
						mButtonUpdate.setEnabled(false); 
						
						mTextViewBeaconStatus.setText(getResources().getString(R.string.status_enabling));
						mTextViewBeaconSSID.setText("");
						mTextViewNumberOfClients.setText("");
						mTextViewIPaddressesOfClients.setText("");
						
					} catch (RemoteException e) {
						e.printStackTrace();
						Log.e(TAG,e.getCause().getMessage());					
					}
					
			      
				}
			});   
  	        
	 }  
	 
	 public void onToggleClicked(View view) {
		 
		 boolean on = ((ToggleButton) view).isChecked();
		  if (on) {
	            // The toggle is enabled
	        	
	        	if(mWifiManager.isWifiEnabled()){   // listening to the broadcast 
					 
					 
					 mWifiManager.setWifiEnabled(false);// disabling WiFi
					 Log.d(TAG, "WiFi is disabled");
						
				 }

				 
				 // enable the Beacon and 
				 //configure the SSID it with prefix *#%Beacon
				 
	    	     String mRandomStr = generateRandomSuffix(); 	    	
		    	 final String mBeaconSSID = PREFIX + mRandomStr; 
		    	 			        						    
			     try {
						mChaskiService.enableBeacon(mBeaconSSID,PASSWORD);
						mToggleButtonBeacon.setEnabled(false);
						mButtonUpdate.setEnabled(false);
						mTextViewBeaconStatus.setText(getResources().getString(R.string.status_enabling));
						
			     } catch (RemoteException e) {
						e.printStackTrace();
						Log.e(TAG,e.getCause().getMessage());
				}
			         				        					
			 }
	
			 else 
			 {
				//Disable the Beacon  
				 
				 try {
					mChaskiService.disableBeacon();
					mToggleButtonBeacon.setEnabled(false);
					mButtonUpdate.setEnabled(false);
					mTextViewBeaconStatus.setText(getResources().getString(R.string.status_disabling));
					mTextViewBeaconSSID.setText("");
					mTextViewNumberOfClients.setText("");
					mTextViewIPaddressesOfClients.setText("");
					
					
				} catch (RemoteException e) {
					e.printStackTrace();
					Log.e(TAG,e.getCause().getMessage());
				}							
			 }
	 }
	 
	 protected String generateRandomSuffix(){ 
         Random randomGenerator = new Random();
         int randomInt = randomGenerator.nextInt(100);
         String randomStr = Integer.toString(randomInt);
         
         return randomStr;
    }
```

# Explore

Run your first Android app using the Chaski framework. 

Play a bit around with the app to explore the feasibility. 

Try to connect with another device (smartphone, tablet, or laptop). 

Or, go ahead and extend the code. 

# Problems

* Check the permissions in the Android manifest
* Check if you have registered correctly to the broadcast receivers TBD put anchor to section
* Anything else, which you could please extend the list for. Thanks :)