- [Integrate the SDK into your app](#integrate-the-sdk-into-your-app) 
- [Track CAS revenue](#track-cas-revenue)
  - [Initialization](#initialization)
  - [Track Impression Level Data](#track-impression-level-data)

## Integrate the SDK into your app
***

The integration of AppMetrica SDK into your application is presented in the official source.

> - [Android](https://appmetrica.yandex.ru/docs/mobile-sdk-dg/concepts/android-initialize.html)
> - [iOS](https://appmetrica.yandex.ru/docs/mobile-sdk-dg/tasks/ios-quickstart.html)
> - [Unity3d](https://appmetrica.yandex.ru/docs/mobile-sdk-dg/concepts/unity-plugin.html)

## Track CAS revenue
### Initialization

<details><summary>Android</summary>
<p>

More information about initialization of CAS SDK [here](https://github.com/cleveradssolutions/CAS-Android/wiki/Initialize-SDK) and AppMetrica SDK [here](https://appmetrica.yandex.ru/docs/mobile-sdk-dg/concepts/android-initialize.html).

```java
public class GlobalApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        
        //Initialize CAS
        CAS.buildManager().initialize(); 

        String key = "{Your_API_key}";
        // Creating an extended library configuration.
        YandexMetricaConfig config = YandexMetricaConfig.newConfigBuilder({Your_API_key}).build();
        // Initializing the AppMetrica SDK.
        YandexMetrica.activate(getApplicationContext(), config);
        // Automatic tracking of user activity.
        YandexMetrica.enableActivityAutoTracking(this);
    }
}
```

Replace `{Your_API_key}` with your `API key`. The `API key` is a unique application identifier that is issued in the AppMetrica web interface during [app registration](https://passport.yandex.com/auth?retpath=https%3A%2F%2Fappmetrica.yandex.com%2Fapplication%2Fnew&origin=appmetrica).

</p>
</details>

<details><summary>iOS</summary>
<p>

More information about initialization of CAS SDK [here](https://github.com/cleveradssolutions/CAS-iOS/wiki/Initialize-SDK) and AppMetrica SDK [here](https://appmetrica.yandex.ru/docs/mobile-sdk-dg/tasks/ios-quickstart.html#initialization).

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey : Any]? = nil) -> Bool
{
    // Initialize CAS
    let manager = CAS.create(managerID: "demo",
                             enableTypes: [.banner, .interstitial, .rewarded],
                             demoAdMode: true) { complete, error in
               print("[CAS Sample] Mediation manager initialization: \(complete) with error: \(String(describing: error))")
           }

    // Initializing the AppMetrica SDK.
    let configuration = YMMYandexMetricaConfiguration.init(apiKey: "{Your_API_key}")
    YMMYandexMetrica.activate(with: configuration!) 
}
```
Replace `{Your_API_key}` with your `API key`. The `API key` is a unique application identifier that is issued in the AppMetrica web interface during [app registration](https://passport.yandex.com/auth?retpath=https%3A%2F%2Fappmetrica.yandex.com%2Fapplication%2Fnew&origin=appmetrica).

</p>
</details>

<details><summary>Unity3d</summary>
<p>

More information about initialization of CAS SDK [here](https://github.com/cleveradssolutions/CAS-Unity3d/wiki/Initialize-SDK) and AppMetrica SDK [here](https://appmetrica.yandex.ru/docs/mobile-sdk-dg/concepts/unity-plugin.html#integration).

#### Initialize CAS SDK
```c#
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

     Map<String, Object> eventParameters = new HashMap<String, Object>();
     eventParameters.put("Network", ad.getNetwork());
     eventParameters.put("AdType", ad.getAdType().name());
     
     if(ad.getPriceAccuracy() != PriceAccuracy.UNDISCLOSED) {
         eventParameters.put("Revenue", ad.getCpm() / 1000);
         eventParameters.put("PriceAccuracy", 
              ad.getPriceAccuracy() == PriceAccuracy.FLOOR ? "FLOOR" : "BID");
     } else { 
         eventParameters.put("PriceAccuracy", "UNDISCLOSED");
     }
    
     YandexMetrica.reportEvent("AdImpression", eventParameters);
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
        var params : [String : Any] = ["AdType": adStatus.adType.description, "Network": adStatus.network]
        
        if (adStatus.priceAccuracy != CASPriceAccuracy.undisclosed) {
            params["Revenue"] = adStatus.cpm / 1000
            
            if (adStatus.priceAccuracy == CASPriceAccuracy.bid) {
                params["PriceAccuracy"] = "BID"
            } else {
                params["PriceAccuracy"] = "FLOOR"
            }
        } else {
            params["PriceAccuracy"] = "UNDISCLOSED"
        }
        
        YMMYandexMetrica.reportEvent("AdImpression", parameters: params);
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
        var metrica = AppMetrica.Instance;
        Dictionary<string, object> impressionData = new Dictionary<string, object>();
        
        impressionData.Add("Network", adMetaData.network.ToString());
        impressionData.Add("AdType", adMetaData.type.ToString());

        if(adMetaData.priceAccuracy != PriceAccuracy.Undisclosed) {
            impressionData.Add( "Revenue", adMetaData.cpm / 1000 );
            impressionData.Add( "PriceAccuracy", 
                  adMetaData.priceAccuracy == PriceAccuracy.Floor ? "Floor" : "Bid");
        } else { 
             impressionData.Add( "PriceAccuracy", "Undisclosed");
        }
    
        metrica.ReportEvent("AdImpression", impressionData);
    }
}
```

</p>
</details>
