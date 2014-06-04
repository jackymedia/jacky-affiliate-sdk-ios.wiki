## Table of Contents

* [Install the SDK](#install)
* [Integrate into your project](#integration)
* [Test mode](#testmode)
* [Showing interstitials](#show_interstitials)
* [Customizing interstitial appearance](#customize_appearance)
* [Preloading interstitials](#preloading)
* [Other helpful methods](#misc)
* [Further information](#further_information)


<a name="install"></a>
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


<a name="integration"></a>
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


<a name="testmode"></a>
## Test mode

To make initial testing easier for you, we provide a **test mode**, which allows you to test all features of the SDK without further configuration in the Jacky Affiliate Dashboard. When test mode is active, the SDK shows only demo ads.

You can toggle test mode via the `testModeEnabled` property on `JKYAffiliateManager`:


```objc
[JKYAffiliateManager sharedManager].testModeEnabled = YES;
```

By default, test mode is **disabled**.


<a name="show_interstitials"></a>
## Showing interstitials

Once initialized with your API key and secret, showing interstitials is as easy as:

```objc
[[JKYAffiliateManager sharedManager] showInterstitialWithCompletionBlock:nil];
```

This will show a fullscreen interstitial with the default style:

![Default interstitial style](wiki/images/interstitial_default_appearance.png)


If you are interested in the outcome of showing the interstitial (that is, if it succeeded or not; when the user dismissed it), you can pass a completion block:

```objc
[[JKYAffiliateManager sharedManager] showInterstitialWithCompletionBlock:^(NSError *error) {
    if(nil == error) {
        // everything went fine
    }
    else {
        // there was some issue
    }
}];
```

You can expect the completion block to always be called: Either after the user has dismissed the interstitial; or if an error occurred (in that case, the block's `error` argument will contain an `NSError` object describing the issue).


<a name="customize_appearance"></a>
## Customize interstitial appearance

If you want, you can customize certain aspects of the interstitial appearance, like the border color, border width, background color, close button colors and the kind of animation used when presenting/dismissing the interstitial. Interstitial appearances are represented by instances of `JKYInterstitialAppearance` and can be configured globally, as well as overridden for individual interstitials.

To configure a custom appearance globally, set the `defaultInterstitialAppearance` property on the `JKYAffiliateManager`:

```objc
JKYInterstitialAppearance *appearance = [JKYInterstitialAppearance appearance];
appearance.borderColor = [UIColor grayColor];
appearance.borderWidth = 10.0f;
appearance.backgroundColor = [[UIColor lightGrayColor] colorWithAlphaComponent:0.8];
appearance.closeButtonCircleFillColor = [UIColor darkGrayColor];
appearance.animation = JKYInterstitialAnimationPerspective;
[[JKYAffiliateManager sharedManager] setDefaultInterstitialAppearance:appearance];
```

This will cause all interstitials to fly in with a fancy 3D effect and to look like this:

![Default interstitial style](wiki/images/interstitial_custom_appearance.png)

You can also specify a custom appearance individually when presenting an interstitial:

```objc
JKYInterstitialAppearance *appearance = [JKYInterstitialAppearance appearance];
appearance.borderWidth = 2.0f;
appearance.animation = JKYInterstitialAnimationSlide;
[[JKYAffiliateManager sharedManager] showInterstitialWithAppearance:appearance completionBlock:nil];
```


Properties that you don't explicitly specify will fallback to their defaults. For a detailed list of all possible customizations (and their default values), please consult the [`JKYInterstitialAppearance` API reference](http://jackymedia.github.io/jacky-affiliate-sdk-ios/Classes/JKYInterstitialAppearance.html).


**Important: Please use custom appearances carefully. They are meant to improve the visual integration of interstitials into your app design, rather than to excessively style them.**



<a name="preloading"></a>
## Improve the user experience - preloading

Since interstitials have to be loaded via the Internet, there is always a delay between calling `showInterstitialWithCompletionBlock:` and the interstitial appearing on the screen. Depending on the user's internet connection, this can be very fast, or take several seconds (or fail completely). To prevent users from having to wait for interstitials (and to make the process more predictable for you), Jacky provides a way to *preload* interstitials:

```objc
[[JKYAffiliateManager sharedManager] preloadInterstitialWithCompletionBlock:^(NSError *error) {
    // ...
}];
```

The (optional) completion block will be called if preloading has either succeeded (in that case the `error` parameter is `nil`), or if an error has occurred. Alternatively, you can always check if there is a preloaded interstitial available via the `hasPreloadedInterstitial` method:

```objc
if([[JKYAffiliateManager sharedManager] hasPreloadedInterstitial]) {
	// do something (e.g. show the interstitial)
}
```

Once preloaded, calling `showInterstitialWithCompletionBlock:` will immediately show the interstitial without any waiting time involved.

#### Important:
To not cause unnecessary (mobile) traffic for your users, you should only preload an interstitial
if you know that you will show it shortly after! Moreover, **preloaded interstitials will expire** after some time (the exact
time should be considered an implementation detail, but expect "a few minutes").

Also, please note that you can only have one cached interstitial at a time. Calling `preloadInterstitialWithCompletionBlock:` if there already is a preloaded interstitial won't have any effect.


<a name="misc"></a>
## Other helpful methods

### Control in-app AppStore screens

When the user taps on an ad that represents another iOS app, the Jacky SDK tries to show the corresponding AppStore page inside the affiliate app via a modal  [`SKStoreProductViewController`](https://developer.apple.com/library/ios/documentation/StoreKit/Reference/SKITunesProductViewController_Ref/SKStoreProductViewController.html), rather than switching to the iOS AppStore app. This has the advantage that your users won't need to leave your app and thus there is no risk that they won't return. However, if for some reason you prefer to open such links externally, you can disable the default behavior:

```objc
[JKYAffiliateManager sharedManager].allowInAppAppStoreScreen = NO;    // default is YES
```


### Cancel asynchronous loading

Both, preloading and showing interstitials are potentially asynchronous operations, since they involve networking. Thus, the Jacky SDK provides a way to cancel any pending loading operation:

```objc
[[JKYAffiliateManager sharedManager] cancelLoadingInterstitial];
```

For example, this might be useful if you called `showInterstitialWithCompletionBlock:` (without prior preloading), but then, while the loading is done in the background, the user navigates to another screen where showing an interstitial won't be appropriate anymore.

**Important:** Please only cancel loading if absolutely necessary to not cause unnecessary (mobile) traffic for your users!


### Query general ability to show interstitials

There are some preconditions for showing interstitials. These include things like the device (currently, only iPhone/iPod touch is supported), the iOS version (iOS6+ required) and whether everything has been initialized properly (especially the API key and secret). If you need to, you can always check if these preconditions are fulfilled:

```objc
if([[JKYAffiliateManager sharedManager] canShowInterstitials]) {
	// ...
}
```

**Important:** This method only checks the **general** ability to show interstitials, but does not tell anything about
the **specific** availability of ads. Thus, even if this method returns `YES`, it might very well happen that there is no
suitable ad available, and thus `showInterstitialWithCompletionBlock:` returns an error.


<a name="further_information"></a>
## Further information

Of course, we also have a [**full API reference**](http://jackymedia.github.io/jacky-affiliate-sdk-ios/).

