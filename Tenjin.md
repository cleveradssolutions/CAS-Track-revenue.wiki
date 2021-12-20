- [Integrate the SDK into your app](#integrate-the-sdk-into-your-app) 
- [Track CAS revenue](#track-cas-revenue)
  - [Initialization](#initialization)
  - [Track Impression Level Data](#track-impression-level-data)

## Integrate the SDK into your app
***

The integration of Tenjin SDK into your application is presented in the official source.

> - [Android](https://docs.tenjin.com/en/send-events/android.html)
> - [iOS](https://docs.tenjin.com/en/send-events/ios.html)
> - [Unity3d](https://docs.tenjin.com/en/send-events/unity.html)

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

        // Initialize Tenjin SDK
        TenjinSDK instance = TenjinSDK.getInstance(this, "<API_KEY>");
        instance.connect();
    }
}
```

Replace `API_KEY` with your API Key. You can find this in your Tenjin [dashboard](https://www.tenjin.com).

</p>
</details>

<details><summary>iOS</summary>
<p>

```objective-c
@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Initialize CAS
    CASMediationManager *manager =
        [CAS createWithManagerID:@"demo"
                     enableTypes:CASTypeInt.everything
                      demoAdMode:YES
                          onInit:^(BOOL complete, NSString *_Nullable error) {
                              NSLog(@"[CAS Sample] Mediation manager initialization: %s with error: %@",
                                    complete ? "true" : "false", error);
                          }];

    // Initialize Adjust
    NSString *yourAppToken = @"{YourAppToken}";
    NSString *environment = ADJEnvironmentSandbox;
    ADJConfig *adjustConfig = [ADJConfig configWithAppToken:yourAppToken
                                            environment:environment];

    [Adjust appDidLaunch:adjustConfig];

    return YES;
}
```

Replace `API_KEY` with your API Key. You can find this in your Tenjin [dashboard](https://www.tenjin.com).

</p>
</details>

<details><summary>Unity3d</summary>
<p>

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

     String apiKey = "<API_KEY>";
     TenjinSDK instance = TenjinSDK.getInstance(this, apiKey);

     Map<String, String> eventParams = new HashMap<>();

     eventParams.put("AdType", adStatusHandler.getAdType().name());
     eventParams.put("Currency", "USD");

     if (adStatusHandler.getPriceAccuracy() != PriceAccuracy.UNDISCLOSED) {
         eventParams.put("Revenue", String.valueOf(adStatusHandler.getCpm()));
         eventParams.put("PriceAccuracy",
                 adStatusHandler.getPriceAccuracy() == PriceAccuracy.BID ? "BID" : "FLOOR");
     } else {
         eventParams.put("PriceAccuracy", "UNDISCLOSED");
     }

     instance.eventAdImpression(adStatusHandler.getNetwork(), new JSONObject(eventParams));
  }
}
```

Replace `API_KEY` with your API Key. You can find this in your Tenjin [dashboard](https://www.tenjin.com).

</p>
</details>

<details><summary>iOS</summary>
<p>

Use our [Ad Content Callback](https://github.com/cleveradssolutions/CAS-iOS/wiki/Ad-Content-Callback) for tracking your Impression Level Data.

```objective-c
@inteface AdExample : UIViewController<CASCallback>

@property (strong, nonatomic) CASMediationManager * _Nullable manager;
@property (strong, nonatomic) IBOutlet CASBannerView *bannerView;

- (CASMediationManager * _Nullable)manager

@implementation AdExample

- (void) createBanner {
   [self.bannerView setTranslatesAutoresizingMaskIntoConstraints:NO];
   [self.bannerView setRootViewController:self];
   [self.bannerView setDelegate:self];
}

- (void) showInterstitial {
    [_manager presentInterstitialFromRootViewController:self callback:self];
}

- (void) showRewarded {
    [_manager presentRewardedAdFromRootViewController:self callback:self]; 
}

- (void) willShownWithAd:(id<CASStatusHandler>)adStatus {
    if (adStatus.priceAccuracy != CASPriceAccuracyUndisclosed) {
        [TenjinSDK sendEventWithName:@"New Impression" andEventValue:[[NSNumber numberWithDouble:adStatus.cpm] stringValue]];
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
            impressionData.Add( "CPM", adMetaData.cpm.ToString() );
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
