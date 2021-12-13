- [Integrate the SDK into your app](#integrate-the-sdk-into-your-app) 
- [Track CAS revenue](#track-cas-revenue)
  - [Initialization](#initialization)
  - [Track Impression Level Data](#track-impression-level-data)

## Integrate the SDK into your app
***

The integration of Adjust SDK into your application is presented in the official source.

> - [Android](https://github.com/adjust/android_sdk)
> - [iOS](https://github.com/adjust/ios_sdk)
> - [Unity3d](https://github.com/adjust/unity_sdk)

## Track CAS revenue
### Initialization

<details><summary>Android</summary>
<p>

```java
import com.adjust.sdk.Adjust;
import com.adjust.sdk.AdjustConfig;

public class GlobalApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        
        // Initialize CAS
        CAS.buildManager().initialize(); 

        // Initialize AdjustSDK
        String appToken = "{YourAppToken}";
        String environment = AdjustConfig.ENVIRONMENT_SANDBOX;
        AdjustConfig config = new AdjustConfig(this, appToken, environment);
        Adjust.onCreate(config);
    }
}
```
Replace `{YourAppToken}` with your app token. You can find this in your Adjust [dashboard](https://www.adjust.com).

Next, you must set the `environment` to either `sandbox` or `production` mode:

```java
String environment = AdjustConfig.ENVIRONMENT_SANDBOX;
String environment = AdjustConfig.ENVIRONMENT_PRODUCTION;
```

> ⚠️ Important: Set the value to `AdjustConfig.ENVIRONMENT_SANDBOX` if (and only if) you or someone else is testing your app. Make sure to set the environment to `AdjustConfig.ENVIRONMENT_PRODUCTION` before you publish the app. Set it back to `AdjustConfig.ENVIRONMENT_SANDBOX `if you start developing and testing it again.

Adjust use this environment to distinguish between real traffic and test traffic from test devices. Keeping the environment updated according to your current status is very important!

</p>
</details>

<details><summary>iOS</summary>
<p>

```swift
#import "Adjust/Adjust.h"
import CleverAdsSolutions

UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Initialize CAS
        let manager = CAS.create(managerID: "demo",
                          enableTypes: [.banner, .interstitial, .rewarded],
                          demoAdMode: true) { complete, error in
            print("[CAS Sample] Mediation manager initialization: \(complete) with error: \(String(describing: error))")
        }

        // Initialize AdjustSDK
        let yourAppToken = "{YourAppToken}"
        let environment = ADJEnvironmentSandbox as? String
        let adjustConfig = ADJConfig(
            appToken: yourAppToken,
            environment: environment)

        Adjust.appDidLaunch(adjustConfig)

        return true
    }
}
```
Replace `{YourAppToken}` with your app token. You can find this in your Adjust [dashboard](https://www.adjust.com).

Next, you must set the `environment` to either `sandbox` or `production` mode:

```java
let environment = ADJEnvironmentSandbox as? String
let environment = ADJEnvironmentProduction as? String
```

> ⚠️ Important: Set the value to `ADJEnvironmentSandbox` if (and only if) you or someone else is testing your app. Make sure to set the environment to `ADJEnvironmentProduction` before you publish the app. Set it back to `ADJEnvironmentSandbox` if you start developing and testing it again.

Adjust use this environment to distinguish between real traffic and test traffic from test devices. Keeping the environment updated according to your current status is very important!

</p>
</details>

<details><summary>Unity3d</summary>
<p>

```c#
using CAS;
using com.adjust.sdk;

class CleverAdsSolutionsDemoScript : MonoBehaviour
{
    IMediationManager manager;
    void Start()
    {
        // Initialize CAS
        manager = builder.Initialize();

        // Initialize AdjustSDK
        string appToken = "{YourAppToken}";
        AdjustEnvironment environment = AdjustEnvironment.Sandbox;

        AdjustConfig config = new AdjustConfig(appToken, environment, true);
        Adjust.start(config);
    }
}
```
Replace `{YourAppToken}` with your app token. You can find this in your Adjust [dashboard](https://www.adjust.com).

Next, you must set the `environment` to either `sandbox` or `production` mode:

```java
AdjustEnvironment environment = AdjustEnvironment.Sandbox;
AdjustEnvironment environment = AdjustEnvironment.Production;
```

> ⚠️ Important: Set the value to `AdjustConfig.ENVIRONMENT_SANDBOX` if (and only if) you or someone else is testing your app. Make sure to set the environment to `AdjustConfig.ENVIRONMENT_PRODUCTION` before you publish the app. Set it back to `AdjustConfig.ENVIRONMENT_SANDBOX `if you start developing and testing it again.

Adjust use this environment to distinguish between real traffic and test traffic from test devices. Keeping the environment updated according to your current status is very important!

</p>
</details>

### Track Impression Level Data
Use our [Ad Content Callback](Ad-Content-Callback) for tracking your Impression Level Data.

```java
class MyActivity implements AdCallback {
  MediationManager manager; 
  CASBannerView banner;

  void createBanner() {
      banner = new CASBannerView(this, manager);
      banner.setListener(this);
  }

  void showInterstitial() {
      manager.showInterstitial(MyActivity.this, this);
  }

  void showRewarded() {
      manager.showRewarded(MyActivity.this, this);
  }

  @Override
  void onShown(AdStatusHandler ad) {
     // Executed when the ad is begin displayed.
     // AdStatusHandler is information of ad impression.

     AdjustEvent adjustEvent = new AdjustEvent(ad.getAdType().name());
     adjustEvent.addCallbackParameter("Network", ad.getNetwork());
     
     if(ad.getPriceAccuracy() != PriceAccuracy.UNDISCLOSED) {
         adjustEvent.setRevenue(ad.getCpm(), "USD");
         adjustEvent.addCallbackParameter("PriceAccuracy", 
              ad.getPriceAccuracy() == PriceAccuracy.FLOOR ? "FLOOR" : "BID");
     } else { 
         adjustEvent.addCallbackParameter("PriceAccuracy", "UNDISCLOSED");
     }
    
     Adjust.trackEvent(adjustEvent);
  }
}
```
