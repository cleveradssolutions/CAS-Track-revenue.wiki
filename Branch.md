- [Integrate the SDK into your app](#integrate-the-sdk-into-your-app) 
- [Track CAS revenue](#track-cas-revenue)
  - [Initialization](#initialization)
  - [Track Impression Level Data](#track-impression-level-data)

## Integrate the SDK into your app
***

The integration of Branch SDK into your application is presented in the official source.

> - [Android](https://help.branch.io/developers-hub/docs/android-basic-integration)
> - [iOS](https://help.branch.io/developers-hub/docs/ios-basic-integration)
> - [Unity3d](https://help.branch.io/developers-hub/docs/unity#configure-the-branch-sdk)

## Track CAS revenue
### Initialization

<details><summary>Android</summary>
<p>

- Add Branch to your CustomApplicationClass.java

```java
public class GlobalApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        
        // Initialize CAS
        CAS.buildManager().initialize(); 

        // Branch object initialization
        Branch.getAutoInstance(this);
    }
}
```

- Add Branch to your `LauncherActivity.java`

```java
public class LauncherActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_launcher);
    }

    @Override public void onStart() {
        super.onStart();
        Branch.sessionBuilder(this).withCallback(branchReferralInitListener).withData(getIntent() != null ? getIntent().getData() : null).init();
    }

    @Override
    protected void onNewIntent(Intent intent) {
        super.onNewIntent(intent);
        setIntent(intent);
        // if activity is in foreground (or in backstack but partially visible) launching the same
        // activity will skip onStart, handle this case with reInitSession
        if (intent != null &&
              intent.hasExtra("branch_force_new_session") && 
              intent.getBooleanExtra("branch_force_new_session")) {
            Branch.sessionBuilder(this).withCallback(branchReferralInitListener).reInit();
        }
    }

    private Branch.BranchReferralInitListener branchReferralInitListener = new Branch.BranchReferralInitListener() {
        @Override
        public void onInitFinished(JSONObject linkProperties, BranchError error) {
            // do stuff with deep link data (nav to page, display content, etc)
        }
    };
```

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

    // Configure Branch SDK
    // if you are using the TEST key
    Branch.setUseTestBranchKey(true)

    // listener for Branch Deep Link data
    Branch.getInstance().initSession(launchOptions: launchOptions) { (params, error) in
    
    return true;
  }
}

func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
    return Branch.getInstance().application(app, open: url, options: options)
}

func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
    // handler for Universal Links
    return Branch.getInstance().continue(userActivity)
}

func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
    // handler for Push Notifications
    Branch.getInstance().handlePushNotification(userInfo)
}
```

</p>
</details>

<details><summary>Unity3d</summary>
<p>

#### Initialize CAS SDK

```c#
class CleverAdsSolutionsDemoScript : MonoBehaviour, IAppsFlyerConversionData
{
    IMediationManager manager;
    void Awake() 
    {
        DontDestroyOnLoad(this);
    }   
 
    void Start()
    {
        // Initialize CAS
        manager = builder.Initialize();
  
        // Initialize AppsFlyer SDK 
        AppsFlyer.initSDK("devkey", "appID", this);
     
        // Start AppsFlyer SDK
        AppsFlyer.startSDK();
    }

    public void onConversionDataSuccess(string conversionData)
    {
        AppsFlyer.AFLog("onConversionDataSuccess", conversionData);
        Dictionary<string, object> conversionDataDictionary = AppsFlyer.CallbackStringToDictionary(conversionData);
        // add deferred deeplink logic here
    }

    public void onConversionDataFail(string error)
    {
        AppsFlyer.AFLog("onConversionDataFail", error);
    }

    public void onAppOpenAttribution(string attributionData)
    {
        AppsFlyer.AFLog("onAppOpenAttribution", attributionData);
        Dictionary<string, object> attributionDataDictionary = AppsFlyer.CallbackStringToDictionary(attributionData);
        // add direct deeplink logic here
    }

    public void onAppOpenAttributionFailure(string error)
    {
        AppsFlyer.AFLog("onAppOpenAttributionFailure", error);
    }
}
```

> ⚠️ Important: Make sure not to call destroy on the game object.

Replace `devkey` with your `AppsFlyer dev key`. Get the [AppsFlyer dev key](https://support.appsflyer.com/hc/en-us/articles/207032066#retrieving-the-dev-key). Replace `appID` with your `Application Id`.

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

     BranchEvent event = new BranchEvent(BRANCH_STANDARD_EVENT.VIEW_AD)
             .setCurrency(CurrencyType.USD)
             .addCustomDataProperty("Network", adStatusHandler.getNetwork());

     switch (adStatusHandler.getAdType()) {
         case Banner:
             event.setAdType(io.branch.referral.util.AdType.BANNER);
             break;
         case Interstitial:
             event.setAdType(io.branch.referral.util.AdType.INTERSTITIAL);
             break;
         case Rewarded:
             event.setAdType(io.branch.referral.util.AdType.REWARDED_VIDEO);
             break;
         default:
             break;
     }

     if (adStatusHandler.getPriceAccuracy() != PriceAccuracy.UNDISCLOSED) {
         event.setRevenue(adStatusHandler.getCpm());
         event.addCustomDataProperty("PriceAccuracy",
                 adStatusHandler.getPriceAccuracy() == PriceAccuracy.BID ? "BID" : "FLOOR");
     } else {
         event.addCustomDataProperty("PriceAccuracy", "UNDISCLOSED");
     }

     event.logEvent(this);  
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
        let event = BranchEvent.standardEvent(.viewAd)
        event.currency = .USD
        
        var params : [String : String] = ["AdType" : adStatus.adType.description, "Network" : adStatus.network]
        
        switch adStatus.adType {
            case .banner:
                event.adType = .banner
                break
            case .interstitial:
                event.adType = .interstitial
                break
            case .rewarded:
                event.adType = .rewardedVideo
                break
            default:
                break
        }
        
        if (adStatus.priceAccuracy != CASPriceAccuracy.undisclosed) {
            let cpm = NSDecimalNumber.init(value: adStatus.cpm)
            event.revenue = cpm
            
            if (adStatus.priceAccuracy == CASPriceAccuracy.bid) {
                params["PriceAccuracy"] = "BID"
            } else {
                params["PriceAccuracy"] = "FLOOR"
            }
        } else {
            params["PriceAccuracy"] = "UNDISCLOSED"
        }
        
        event.customData = params
        
        event.logEvent()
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
        
        impressionData.add(AFInAppEventParameterName.AD_REVENUE_NETWORK_NAME, adMetaData.network.ToString());
        impressionData.add(AFInAppEventParameterName.AD_REVENUE_AD_TYPE, ad.getAdType().name());

        if(adMetaData.priceAccuracy != PriceAccuracy.Undisclosed) {
             impressionData.add(AFInAppEventParameterName.REVENUE, adMetaData.cpm);
             impressionData.add("PriceAccuracy", 
                  adMetaData.priceAccuracy == PriceAccuracy.Floor ? "Floor" : "Bid");
        } else { 
             impressionData.add("PriceAccuracy", "Undisclosed");
        }
    
        AppsFlyer.sendEvent(AFInAppEventType.AD_VIEW, impressionData);
    }
}
```

</p>
</details>
