- [Integrate the SDK into your app](#integrate-the-sdk-into-your-app) 
- [Track CAS revenue](#track-cas-revenue)
  - [Initialization](#initialization)
  - [Track Impression Level Data](#track-impression-level-data)

## Integrate the SDK into your app
***

The integration of MyTracker SDK into your application is presented in the official source.

> - [Android](https://tracker.my.com/docs/sdk/android/api?lang=ru)
> - [iOS](https://tracker.my.com/docs/sdk/ios/api)
> - [Unity3d](https://tracker.my.com/docs/sdk/unity/api)

## Track CAS revenue
### Initialization

<details><summary>Android</summary>
<p>

```java
public class GlobalApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        
        // Initialize CAS
        CAS.buildManager().initialize(); 

        // Initialize myTracker SDK
        MyTracker.initTracker(SDK_KEY, this);
    }
}
```

Replace `SDK_KEY` with your SDK Key. You can find this in your myTarget [dashboard](https://tracker.my.com).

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

    // Initialize Kochava SDK
    KVATracker.shared.start(withAppGUIDString: "_YOUR_APP_GUID_")
}
```

Replace `_YOUR_APP_GUID_` with your App GUID. You can find this in your Kochava [dashboard](https://go.kochava.com/session).

</p>
</details>

<details><summary>Unity3d</summary>
<p>

We recommend placing the Kochava Configuration Prefab in your launch scene, although this can be done elsewhere if needed. Starting the tracker as early as possible will provide more accurate session reporting and help to ensure the tracker has been started before using it. Keep in mind the tracker can only be configured and started once per launch.

![](https://s34036.pcdn.co/wp-content/uploads/2019/06/UnitySDKIntegration_BasicConfiguration_20190625.gif)

This string should be set to your `Kochava App GUID`, which can be found in your Edit App page within the Kochava [dashboard](https://go.kochava.com/session). This value is always required (unless a Partner Name is set).

An individual Kochava App should be created for each published platform and its App GUID placed in its appropriate spot in the inspector. The `Unity Editor App GUID` will be used within the Editor and for any platform that a specific App GUID was not specified.
</p>
</details>

### Track Impression Level Data

<details><summary>Android</summary>
<p>

Use our [Ad Content Callback](https://github.com/cleveradssolutions/CAS-Android/wiki/Ad-Content-Callback) for tracking your Impression Level Data.

```java
class MyActivity extends Activity implements AdCallback {
  MediationManager manager; 
  CASBannerView banner;
  FirebaseAnalytics mFirebaseAnalytics;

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

     Map<String, String> eventParams = new HashMap<>();

     eventParams.put("AdType", adStatusHandler.getAdType().name());
     eventParams.put("Currency", "USD");
     eventParams.put("Network", adStatusHandler.getNetwork());

     if (adStatusHandler.getPriceAccuracy() != PriceAccuracy.UNDISCLOSED) {
         eventParams.put("Revenue", String.valueOf(adStatusHandler.getCpm()));
         eventParams.put("PriceAccuracy",
                 adStatusHandler.getPriceAccuracy() == PriceAccuracy.BID ? "BID" : "FLOOR");
     } else {
         eventParams.put("PriceAccuracy", "UNDISCLOSED");
     }

     MyTracker.trackEvent("New impression", eventParams);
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
        let event = KVAEvent(type: .adView)
        
        event.adTypeString = adStatus.adType.description
        event.adNetworkNameString = adStatus.network
        event.currencyString = "USD"
        
        var params : [String : String]
        
        if (adStatus.priceAccuracy != CASPriceAccuracy.undisclosed) {
            event.priceDoubleNumber = NSNumber(value: adStatus.cpm)
            
            if (adStatus.priceAccuracy == CASPriceAccuracy.bid) {
                params["PriceAccuracy"] = "BID"
            } else {
                params["PriceAccuracy"] = "FLOOR"
            }
        } else {
            params["PriceAccuracy"] = "UNDISCLOSED"
        }
        
        event.infoDictionary = params
        
        event.send()
    }
}

```

</p>
</details>

<details><summary>Unity3d</summary>
<p>

Use our [Ad Content Callback](https://github.com/cleveradssolutions/CAS-Unity/wiki/Impression-Level-Data) for tracking your Impression Level Data.

```c#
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
        Kochava.Event adEvent = new Kochava.Event( Kochava.EventType.AdView );

        adEvent.adType = adMetaData.type.ToString();
        adEvent.adNetworkName = adMetaData.network.ToString();
        adEvent.currency = "USD";

        if ( adMetaData.priceAccuracy != PriceAccuracy.Undisclosed )
            adEvent.price = adMetaData.cpm;

        adEvent.SetCustomValue( "PriceAccuracy", adMetaData.priceAccuracy.ToString() );

        Kochava.Tracker.SendEvent( adEvent );
    }
}
```

</p>
</details>
