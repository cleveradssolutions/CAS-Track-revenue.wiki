- [Integrate the SDK into your app](#integrate-the-sdk-into-your-app) 
- [Track CAS revenue](#track-cas-revenue)
  - [Initialization](#initialization)
  - [Track Impression Level Data](#track-impression-level-data)

## Integrate the SDK into your app
***

The integration of AppsFlyer SDK into your application is presented in the official source.

> - [Android](https://dev.appsflyer.com/hc/docs/install-android-sdk)
> - [iOS](https://dev.appsflyer.com/hc/docs/install-ios-sdk)
> - [Unity3d](https://support.appsflyer.com/hc/en-us/articles/360007314277-Unity-plugin-V6-integration-guide-for-developers#integration)

## Track CAS revenue
### Initialization

<details><summary>Android</summary>
<p>

```java
public class GlobalApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        
        //Initialize CAS
        CAS.buildManager().initialize(); 

        //Initialize AppsFlyer SDK
        AppsFlyerLib.getInstance().init(<AF_DEV_KEY>, null, this);
        
        //Start AppsFlyer SDK
        AppsFlyerLib.getInstance().start(this);
    }
}
```

Replace `<AF_DEV_KEY>` with your `AppsFlyer dev key`. Get the [AppsFlyer dev key](https://support.appsflyer.com/hc/en-us/articles/207032066#retrieving-the-dev-key).

</p>
</details>

<details><summary>iOS</summary>
<p>

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey : Any]? = nil) -> Bool
{
    // Initialize CAS
    let manager = CAS.create(managerID: "demo",
                             enableTypes: [.banner, .interstitial, .rewarded],
                             demoAdMode: true) { complete, error in
               print("[CAS Sample] Mediation manager initialization: \(complete) with error: \(String(describing: error))")
           }

    // Configure AppsFlyer SDK
    AppsFlyerLib.shared().appsFlyerDevKey = "<AF_DEV_KEY>"
    AppsFlyerLib.shared().appleAppID = "<APPLE_APP_ID>"
        
    // Start AppsFlyer SDK
    AppsFlyerLib.shared().start()
}
```
Replace `<AF_DEV_KEY>` with your `AppsFlyer dev key`. Get the [AppsFlyer dev key](https://support.appsflyer.com/hc/en-us/articles/207032066#retrieving-the-dev-key). Replace `<APPLE_APP_ID>` with your `Apple App Id`.

</p>
</details>

<details><summary>Unity3d</summary>
<p>

#### Initialize CAS SDK
```c#
using CAS;

class CleverAdsSolutionsDemoScript : MonoBehaviour
{
    IMediationManager manager;
    void Start()
    {
        // Initialize CAS
        manager = builder.Initialize();
    }
}
```

#### Add AppMetrica prefab on the scene

![](https://yastatic.net/doccenter/images/tech2.yandex.ru/en/appmetrica/doc/freeze/Pmx4PmDfj9_ouHVJuzu1UMPDU8w.png)

Open the `Assets/AppMetrica` folder and drag the prefab `AppMetrica` to the project's main stage. 

If the plugin is integrated this way, the `AppMetrica` script on the added prefab automatically initializes the `AppMetrica SDK` and configures tracking of sessions and errors.

> ⚠️ The added `AppMetrica prefab` is a singleton. It isn't deleted when switching to a new Unity stage, and it deletes other objects that the AppMetrica script is installed on.

#### Configure the AppMetrica plugin

In the `Inspector` panel specify the settings for the prefab added to the scene:

![](https://yastatic.net/doccenter/images/tech2.yandex.ru/en/appmetrica/doc/freeze/pErlHBNUnWKgK7u491ljOh0lUCo.png)

`API key` — The unique application identifier that is issued in the AppMetrica web interface during [app registration](https://passport.yandex.com/auth?retpath=https%3A%2F%2Fappmetrica.yandex.com%2Fapplication%2Fnew&origin=appmetrica).    
`Exceptions Reporting` — Enable or disable sending errors.    
`Session Timeout Sec` — The timeout for ending the session if the app is inactive.    
`Location Tracking` — Enable or disable transmitting location data.    
`Logs` — Enable or disable logging the library's activity.    
`Handle First Activation As Update` — Enable or disable the ability to confirm that the first launch of an app with the AppMetrica Plugin is an app update, and not an install.     
`StatisticsSending` — Enable or disable sending statistics.     

</p>
</details>

### Track Impression Level Data

<details><summary>Android</summary>
<p>

Use our [Ad Content Callback](https://github.com/cleveradssolutions/CAS-Android/wiki/Ad-Content-Callback) for tracking your Impression Level Data.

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

     Map<String, Object> eventValues = new HashMap<String, Object>();
     eventValues.put(AFInAppEventParameterName.AD_REVENUE_AD_TYPE, adStatusHandler.getAdType().name());
     eventValues.put(AFInAppEventParameterName.AD_REVENUE_NETWORK_NAME, adStatusHandler.getNetwork());

     if (adStatusHandler.getPriceAccuracy() != PriceAccuracy.UNDISCLOSED) {
         eventValues.put(AFInAppEventParameterName.REVENUE, adStatusHandler.getCpm());
         eventValues.put("PriceAccuracy",
                 adStatusHandler.getPriceAccuracy() == PriceAccuracy.BID ? "BID" : "FLOOR");
     } else {
         eventValues.put("PriceAccuracy", "UNDISCLOSED");
     }

     AppsFlyerLib.getInstance().logEvent(getApplicationContext(),
             AFInAppEventType.AD_VIEW, eventValues);
  }
}
```

</p>
</details>

<details><summary>iOS</summary>
<p>

Use our [Ad Content Callback](https://github.com/cleveradssolutions/CAS-iOS/wiki/Ad-Content-Callback) for tracking your Impression Level Data.

```swift
class AdExample : UIViewController, CASCallback {
    let manager: CASMediationManager
    @IBOutlet var bannerView: CASBannerView!
    
    func createBanner() {
        bannerView.rootViewController = self
        bannerView.delegate = self
    }
    
    func showInterstitial() {
        manager.presentInterstitial(fromRootViewController: self, callback: self)
    }
    
    func showRewarded() {
        manager.presentRewardedAd(fromRootViewController: self, callback: self)
    }

    func willShown(ad adStatus: CASStatusHandler) {
        var params : [String : Any] = [AFEventParamAdRevenueAdType: adStatus.adType.description, AFEventParamAdRevenueNetworkName: adStatus.network]
        
        if (adStatus.priceAccuracy != CASPriceAccuracy.undisclosed) {
            params[AFEventParamRevenue] = adStatus.cpm
            
            if (adStatus.priceAccuracy == CASPriceAccuracy.bid) {
                params["PriceAccuracy"] = "BID"
            } else {
                params["PriceAccuracy"] = "FLOOR"
            }
        } else {
            params["PriceAccuracy"] = "UNDISCLOSED"
        }
        
        AppsFlyerLib.shared().logEvent(AFEventAdView, withValues: params)
    }
}

```

</p>
</details>

<details><summary>Unity3d</summary>
<p>

Use our [Ad Content Callback](https://github.com/cleveradssolutions/CAS-Unity/wiki/Impression-Level-Data) for tracking your Impression Level Data.

```c#
using CAS;
using System.Collections.Generic;

class CleverAdsSolutionsDemoScript : MonoBehaviour
{
    IMediationManager manager;
    
    void Start()  
    {
        manager.OnBannerAdOpening += onAdOpening;
        manager.OnInterstitialAdOpening += onAdOpening;
        manager.OnRewardedAdOpening += onAdOpening;
    }

    void showInterstitial()
    {
        manager.ShowAd( AdType.Interstitial );
    }

    void showRewarded()
    {
        manager.ShowAd( AdType.Rewarded );
    } 

    void showBanner()
    {
        manager.ShowAd( AdType.Banner );
    }
     
    void onAdOpening(AdMetaData adMetaData)
    {
        // Executed when the ad is begin displayed.
        // AdStatusHandler is information of ad impression.
        var metrica = AppMetrica.Instance;
        Dictionary<string, string> impressionData = new Dictionary<string, string>();
        
        impressionData.add("Network", adMetaData.network.ToString());
        impressionData.add("AdType", ad.getAdType().name());

        if(adMetaData.priceAccuracy != PriceAccuracy.Undisclosed) {
             impressionData.add("CPM", adMetaData.cpm);
             impressionData.add("PriceAccuracy", 
                  adMetaData.priceAccuracy == PriceAccuracy.Floor ? "Floor" : "Bid");
        } else { 
             aimpressionData.add("PriceAccuracy", "Undisclosed");
        }
    
        metrica.ReportEvent("New impression", impressionData);
    }
}
```

</p>
</details>
