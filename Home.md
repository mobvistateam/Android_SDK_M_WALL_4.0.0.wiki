###Mobvista SDk M

###V4.0.0

The "M" version of MobvistaSDK.
    
    
### Quick Start
> NOTES:
> * The code samples in this document can be copy/pasted into your source code
> * Please notice that "Quick Start" steps are **mandatory**


***Including Mobvista SDK jar file***
Copy **Mobvista_SDK_M_x.x.x.jar** file to the **“libs”** directory of your project.



***Update your Manifest file***
Under the main manifest tag, add the following permissions:
```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```
    
And in application tag, add the following activity:'
```xml
    <!-- MobvistaSDK *begin* -->
    <activity
        android:name="com.mobvista.sdk.m.core.AdMobvistaAct"
        android:screenOrientation="portrait">
    </activity>
    <!-- MobvistaSDK *end* -->
```
    
    
***Facebook SDK integration***
> NOTES:     
**> Facebook needs android API level 9 or higher**       
**> Facebook needs to improt AudienceNetwork.jar to your libs**

    
    
     
### Shuffle Icon
    
***Shuffle Icon ad: an icon in your app, when user click it, Jump to GooglePlay which the ad is.***      
steps:     
1. initialization SDK   
2. load ad data (campaign, see below)    
3. create your UI stuff (the icon)    
4. register the view (your icon in step 2) to SDK    
5. release SDK
    
Sample：
```java

 //STEP1: Initialization the SDK
  mobvistaAd = new MobvistaAd(this, "Mobvista APPID",  "Mobvista APIKEY", "Facebook Placement ID");
 
 //STEP2: Load ad
  mobvistaAd.loadAd(new AdListener() {
      @Override
      public void onAdLoaded(Campaign campaign) {
          // Here you get the campaign, use the data & establish your UI stuff.
      }

       @Override
      public void onAdLoadError(String msg) {
         
      }

      @Override
      public void onAdClick(Campaign campaign) {
          
      }
  });

 //STEP3: when UI is ready, register your view to SDK and Let SDK to handle the tracking.
 mobvistaAd.registerView(mBtn3, null);

 //Or with AdTrackingListener
 //mobvistaAd.registerView(mBtn3, new AdTrackingListener() {
 //    //hide the methods here...
 //});
 

```
    
    
    
### Appwall

***Appwall ad: an icon in your app, when user click it, open a full-screen page to show tabs or list of apps***        
steps:     
1. initialization SDK   
2. get icon drawable (optional)    
3. show the wall    
4. release SDK

```java

 //STEP1: Initialization the SDK
 mobvistaAd = new MobvistaAd(this, "Mobvista APPID",  "Mobvista APIKEY", "Facebook Placement ID");
 
 //STEP2: In some cases, you need to set your icon with remote image from SDK, you can get drawable like this:
 Drawable drawable = mobvistaAd.loadWallIcon(new WallIconCallback() {
			
	@Override
	public void loaded(Drawable drawable) {
            //myWallIcon is the view which click to show the adWall in your project.
            myWallIcon.setImageDrawable(drawable);
	}
	
	@Override
	public void failed() {
		
	}
 });
 //myWallIcon is the view which click to show the adWall in your project.
 myWallIcon.setImageDrawable(drawable);

 //STEP3: when user click your icon, show appwall.
 mobvistaAd.clickWall();
 
 //Normally you should call clickWall() in onClick().
 //public void onClick(View v) {
 //   if(v.getId() == R.id.my_icon){
 //   	  mobvistaAd.clickWall();
 //   }
 //}

```
     
### Release the SDK
     protected void onDestroy() {
		mobvistaAd.release();
		super.onDestroy();
     }
     




**Entity Detail: Campaign**
```java

    private long id;

    private String packageName;   //package name of this Campaign

    private String appName;       //app name of this Campaign

    private String appDesc;       //app description

    private String iconUrl;       //icon url

    private String imageUrl;      //image url

```

### Code Obfuscation
    
> NOTE     
> If you need to obfuscation your code with proguard, please exclude the mobvista's .jar file like this:    
> and other jar files SDK needs    
     
```
-keep class com.mobvista.** {*; } 
-keep interface com.mobvista.** {*; } 
```
