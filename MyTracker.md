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

More information about initialization of CAS SDK [here](https://github.com/cleveradssolutions/CAS-Android/wiki/Initialize-SDK) and Adjust SDK [here](https://tracker.my.com/docs/sdk/android/api?lang=ru#initialize).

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

More information about initialization of CAS SDK [here](https://github.com/cleveradssolutions/CAS-iOS/wiki/Initialize-SDK) and Adjust SDK [here](https://tracker.my.com/docs/sdk/ios/api?lang=ru#initialize).

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey : Any]? = nil) -> Bool
{
    // Initialize CAS
    let manager = CAS.create(managerID: "demo",
                             enableTypes: [.banner, .interstitial, .rewarded],
                             demoAdMode: true) { complete, error in
               print("[CAS Sample] Mediation manager initialization: \(complete) with error: \(String(describing: error))")
           }

    // Initialize MyTracker SDK
    MRMyTracker.setupTracker(SDK_KEY)
}
```

Replace `SDK_KEY` with your SDK Key. You can find this in your myTarget [dashboard](https://tracker.my.com).

</p>
</details>

<details><summary>Unity3d</summary>
<p>

More information about initialization of CAS SDK [here](https://github.com/cleveradssolutions/CAS-Unity/wiki/Initialize-SDK) and Adjust SDK [here](https://tracker.my.com/docs/sdk/unity/api?lang=ru#initialize).

```c#
class CleverAdsSolutionsDemoScript : MonoBehaviour
{
    IMediationManager manager;
    void Start()
    {
        // Initialize CAS
        manager = builder.Initialize();

        // Initialize MyTracker SDK
        #if UNITY_IOS
            MyTracker.Init("SDK_KEY_IOS");
        #elif UNITY_ANDROID
            MyTracker.Init("SDK_KEY_ANDROID");
        #endif
    }
}
```

Replace `SDK_KEY_ANDROID` with your Android SDK Key and `SDK_KEY_IOS` with your iOS SDK Key You can find them in your myTarget [dashboard](https://tracker.my.com).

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
         eventParams.put("Revenue", String.format("%f", cpm / 1000));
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
        var params : [String : String] = ["AdType": adStatus.adType.description, "Network": adStatus.network]
                
        if (adStatus.priceAccuracy != CASPriceAccuracy.undisclosed) {
            params["Revenue"] = String(format: "%f", adStatus.cpm / 1000)
                    
            if (adStatus.priceAccuracy == CASPriceAccuracy.bid) {
                params["PriceAccuracy"] = "BID"
            } else {
                params["PriceAccuracy"] = "FLOOR"
            }
        } else {
            params["PriceAccuracy"] = "UNDISCLOSED"
        }
             
        MRMyTracker.trackEvent(withName: "New impression", eventParams: params)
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
        Dictionary<string, string> impressionData = new Dictionary<string, string>();
        
        impressionData.Add("Network", adMetaData.network.ToString());
        impressionData.Add( "AdType", adMetaData.type.ToString());

        if(adMetaData.priceAccuracy != PriceAccuracy.Undisclosed) {
            impressionData.Add( "Revenue", Convert.ToDecimal( cpm / 1000 ).ToString());
            impressionData.Add( "PriceAccuracy", 
                 adMetaData.priceAccuracy == PriceAccuracy.Floor ? "Floor" : "Bid");
        } else { 
             impressionData.Add( "PriceAccuracy", "Undisclosed");
        }

        MyTracker.TrackEvent( "New impression", impressionData );
    }
}
```

</p>
</details>
