## Install the SDK

### CocoaPods
The recommended way to install the Jacky Affiliates SDK is to use [CocoaPods](http://www.cocoapods.org). Just add the `JackyAffiliateSDK` pod to your `Podfile`:

```ruby
pod "JackyAffiliateSDK" 
```

Now run `pod install` and you're ready to go.


### Manual

Alternatively, if you don't want to (or can't) use CocoaPods, you can install the SDK manually. To make the integration easier for you, we provide a framework package rather than a plain static library with separate headers.


#### Step 1: Download
Download the SDK archive from **TODO** and unzip it to an arbitrary location.

#### Step 2: Add Jacky framework to project
Open the folder that was unzipped and drag and drop the `JackyAffiliateSDK.framework` folder into the "Frameworks" group in your Xcode project (or somewhere else, if you want).

![Drag framework](wiki/images/framework_installation_1_drag_drop.png)

The "add files" dialog opens. Make sure to check "Copy items into destination group's folder (if needed)" to make sure the files end up in your project (rather than being referenced from your unzip location).

![Add dialog](wiki/images/framework_installation_2_add_dialog.png)


#### Step 3: Link with system frameworks
The Jacky Affiliate SDK needs your project to be linked with some system frameworks.

Select your project in the project navigator on the left, then select your app's target and select the "Build Phases" tab. Open the "Link Binary With Libraries" section and click **+** to add additional frameworks.

![Build phases](wiki/images/framework_installation_3_target_build_phases.png)


Find the **AdSupport** framework and add it. Repeat the process for the **StoreKit**, **QuartzCore** and **CoreGraphics** frameworks (if not already in the list).

![Add system framework](wiki/images/framework_installation_4_ad_support.png)

Finally, make sure that the **AdSupport** and **StoreKit** frameworks are marked as "optional" to ensure compatibility with iOS versions before iOS6.

![Make framework optional](wiki/images/framework_installation_5_optional_frameworks.png)



## Integration

To get started, your app needs to identify itself. To do this, open your `AppDelegate.m` file, import the SDK's main header file and call `[JKYAffiliateManager startWithAPIKey:andAPISecret:]` in `application:didFinishLaunchingWithOptions:`:

```objc
#import <JackyAffiliateSDK/JackyAffiliateSDK.h>

...

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // ...
    
    [[JKYAffiliateManager sharedManager] startWithAPIKey:@"<YOUR API KEY>"
                                            andAPISecret:@"<YOUR API SECRET>"];

    // ...
}
```

You can obtain your API key and secret from the [Jacky Affiliate Dashboard](http://www.example.com) **TODO**.


## Test mode

To make initial testing easier for you, we provide a **test mode**, which allows you to test all features of the SDK without further configuration in the Jacky Affiliate Dashboard. When test mode is active, the SDK shows only demo ads.

You can toggle test mode via the `testModeEnabled` property on `JKYAffiliateManager`:


```objc
[JKYAffiliateManager sharedManager].testModeEnabled = YES;
```

By default, test mode is **disabled**.


## Further information

Of course, we also have a [**full API reference**](http://jackymedia.github.io/jacky-affiliate-sdk-ios/).

