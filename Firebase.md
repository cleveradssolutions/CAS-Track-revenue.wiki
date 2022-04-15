- [Integrate the SDK into your app](#integrate-the-sdk-into-your-app) 
- [Track CAS revenue](#track-cas-revenue)
  - [Initialization](#initialization)
  - [Track Impression Level Data](#track-impression-level-data)

## Integrate the SDK into your app
***

The integration of Firebase SDK into your application is presented in the official source.

> - [Android](https://firebase.google.com/docs/android/setup)
> - [iOS](https://firebase.google.com/docs/ios/setup)
> - [Unity3d](https://firebase.google.com/docs/unity/setup)

## Track CAS revenue
### Initialization

<details><summary>Android</summary>
<p>

More information about initialization of CAS SDK [here](https://github.com/cleveradssolutions/CAS-Android/wiki/Initialize-SDK) and Firebase SDK [here](https://firebase.google.com/docs/analytics/get-started?platform=android).

```java
public class GlobalApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        
        //Initialize CAS
        CAS.buildManager().initialize(); 
    }
}
```

```java
public class MyActivity extends Activity {
    private FirebaseAnalytics mFirebaseAnalytics;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // Obtain the FirebaseAnalytics instance.
        mFirebaseAnalytics = FirebaseAnalytics.getInstance(this);
    }
}
```

</p>
</details>

<details><summary>iOS</summary>
<p>

More information about initialization of CAS SDK [here](https://github.com/cleveradssolutions/CAS-iOS/wiki/Initialize-SDK) and Firebase SDK [here](https://firebase.google.com/docs/analytics/get-started?platform=ios).

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey : Any]? = nil) -> Bool
{
    // Initialize CAS
    let manager = CAS.create(managerID: "demo",
                             enableTypes: [.banner, .interstitial, .rewarded],
                             demoAdMode: true) { complete, error in
               print("[CAS Sample] Mediation manager initialization: \(complete) with error: \(String(describing: error))")
           }

    FirebaseApp.configure()
}
```

</p>
</details>

<details><summary>Unity3d</summary>
<p>

More information about initialization of CAS SDK [here](https://github.com/cleveradssolutions/CAS-Unity/wiki/Initialize-SDK) and Firebase SDK [here](https://firebase.google.com/docs/analytics/unity/start).

```c#
class CleverAdsSolutionsDemoScript : MonoBehaviour
{
    IMediationManager manager;
 
    void Start()
    {
        // Initialize CAS
        manager = builder.Initialize();
  
        // Initialize Firebase SDK 
        Firebase.FirebaseApp.CheckAndFixDependenciesAsync().ContinueWith(task => {
            var dependencyStatus = task.Result;
            if (dependencyStatus == Firebase.DependencyStatus.Available) {
                // Create and hold a reference to your FirebaseApp,
                // where app is a Firebase.FirebaseApp property of your application class.
                app = Firebase.FirebaseApp.DefaultInstance;
                // Set a flag here to indicate whether Firebase is ready to use by your app.
            } else {
                UnityEngine.Debug.LogError(System.String.Format(
                     "Could not resolve all Firebase dependencies: {0}", dependencyStatus));
                // Firebase Unity SDK is not safe to use here.
            }
        });
    }
}
```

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

     Bundle bundle = new Bundle();
     bundle.putString(FirebaseAnalytics.Param.AD_PLATFORM, "CAS")
     bundle.putString(FirebaseAnalytics.Param.AD_UNIT_NAME, manager.getManagerID())
     bundle.putString(FirebaseAnalytics.Param.CURRENCY, "USD");
     bundle.putString(FirebaseAnalytics.Param.AD_SOURCE, ad.getNetwork());
     bundle.putString(FirebaseAnalytics.Param.AD_FORMAT, ad.getAdType().name());

     if (ad.getPriceAccuracy() != PriceAccuracy.UNDISCLOSED) {
         bundle.putDouble(FirebaseAnalytics.Param.VALUE, ad.getCpm() / 1000 );
         bundle.putString("PriceAccuracy",
                 ad.getPriceAccuracy() == PriceAccuracy.BID ? "BID" : "FLOOR");
     } else {
         bundle.putString("PriceAccuracy", "UNDISCLOSED");
     }

     mFirebaseAnalytics.logEvent(FirebaseAnalytics.Event.AD_IMPRESSION, bundle);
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

    func willShown(ad: CASStatusHandler) {
        var params : [String : Any] = [AnalyticsParameterAdFormat : ad.adType.description,
                                          AnalyticsParameterAdSource : ad.network,
                                          AnalyticsParameterCurrency : "USD"
                                          AnalyticsParameterAdPlatform : "CAS"
                                          AnalyticsParameterAdUnitName : manager.managerID ]
        
        
        if (ad.priceAccuracy != CASPriceAccuracy.undisclosed) {
            params[AnalyticsParameterValue] = ad.cpm / 1000 
            
            if (ad.priceAccuracy == CASPriceAccuracy.bid) {
                params["PriceAccuracy"] = "BID"
            } else {
                params["PriceAccuracy"] = "FLOOR"
            }
        } else {
            params["PriceAccuracy"] = "UNDISCLOSED"
        }
        
        Analytics.logEvent(AnalyticsEventAdImpression, parameters: params)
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
        List<Firebase.Analytics.Parameter> firebaseParams = new List<Firebase.Analytics.Parameter>();

        firebaseParams.Add( new Firebase.Analytics.Parameter( 
            Firebase.Analytics.FirebaseAnalytics.ParameterAdPlatform, 
            "CAS" ) );
        firebaseParams.Add( new Firebase.Analytics.Parameter( 
            Firebase.Analytics.FirebaseAnalytics.ParameterAdUnitName, 
            manager.managerID ) );
        firebaseParams.Add( new Firebase.Analytics.Parameter( 
            Firebase.Analytics.FirebaseAnalytics.ParameterAdFormat, 
            adMetaData.type.ToString() ) );
        firebaseParams.Add( new Firebase.Analytics.Parameter( 
            Firebase.Analytics.FirebaseAnalytics.ParameterAdSource, 
            adMetaData.network.ToString() ));
        firebaseParams.Add( new Firebase.Analytics.Parameter( 
            Firebase.Analytics.FirebaseAnalytics.ParameterCurrency, 
            "USD" ));

        if ( adMetaData.priceAccuracy != PriceAccuracy.Undisclosed )
            firebaseParams.Add( new Firebase.Analytics.Parameter( 
                 Firebase.Analytics.FirebaseAnalytics.ParameterValue, 
                 adMetaData.cpm / 1000 ) );

        firebaseParams.Add( new Firebase.Analytics.Parameter( 
            "PriceAccuracy", 
            adMetaData.priceAccuracy.ToString() ) );

        Firebase.Analytics.FirebaseAnalytics.LogEvent( 
            Firebase.Analytics.FirebaseAnalytics.EventAdImpression, 
            firebaseParams.ToArray() );
    }
}
```

</p>
</details>
