## Table of Contents

* [Install the SDK](#install)
* [Integrate into your project](#integration)
* [Test mode](#testmode)
* [Modal advertisements](#modal_ads)
	* [Loading modal advertisements](#load_modal_ads)
	* [Showing modal advertisements](#show_modal_ads)
	* [Customizing appearance of modal advertisements](#customize_modal_ads)
* [Banners](#banners)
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
Download the latest [SDK archive ZIP](https://github.com/jackymedia/jacky-affiliate-sdk-ios/archive/2.0.zip) and unzip it to an arbitrary location.

#### Step 2: Add Jacky Affiliate framework to project
Open the folder that was unzipped and drag and drop the `JackyAffiliateSDK.framework` folder into the "Frameworks" group in your Xcode project (or somewhere else, if you want).

![Drag framework](wiki/images/framework_installation_1_drag_drop.png)

The "add files" dialog opens. Make sure to check "Copy items into destination group's folder (if needed)" to make sure the files end up in your project (rather than being referenced from your unzip location).

![Add dialog](wiki/images/framework_installation_2_add_dialog.png)


#### Step 3: Link with system frameworks
The Jacky Affiliate SDK needs your project to be linked with some system frameworks.

Select your project in the project navigator on the left, then select your app's target and select the "Build Phases" tab. Open the "Link Binary With Libraries" section and click **+** to add additional frameworks.

![Build phases](wiki/images/framework_installation_3_target_build_phases.png)


Find the **AdSupport** framework and add it. Repeat the process for the **StoreKit**, **QuartzCore**, **CoreGraphics**, **SystemConfiguration** and **libz.tbd** (or libz.dylib, depending on your Xcode version) frameworks (if not already in the list).

![Add system framework](wiki/images/framework_installation_4_ad_support.png)

Finally, make sure that the **AdSupport** and **StoreKit** frameworks are marked as "optional" to ensure compatibility with iOS versions before iOS6.

![Make framework optional](wiki/images/framework_installation_5_optional_frameworks.png)


#### Step 4: Build Settings

In your main target's Build Settings, find the **Other Linker Flags** settings and add `-lc++` to the list (if not already there).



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

You can obtain your API key and secret from the [Jacky Affiliate Dashboard](https://www.jackymedia.com/affiliate).


<a name="testmode"></a>
## Test mode

To make initial testing easier for you, we provide a **test mode**, which allows you to test all features of the SDK without further configuration in the Jacky Affiliate Dashboard. When test mode is active, the SDK shows only demo ads.

You can toggle test mode via the `testModeEnabled` property on `JKYAffiliateManager`:


```objc
[JKYAffiliateManager sharedManager].testModeEnabled = YES;
```

By default, test mode is **disabled**.

**Please note:** Even with test mode enabled, you still need a Jacky affiliate account and call `[JKYAffiliateManager startWithAPIKey:andAPISecret:]` with your API key and API secret!



<a name="modal_ads"></a>
## Modal advertisements
 
Jacky supports two types of modal advertisements:
 
 - **Interstials**, which have a fixed size that is smaller than the screen size and are displayed ontop of your apps UI, and
 - **Overlays**, which cover the whole screen.

All methods related to modal advertisements exist in two flavors, once for interstitials and once for overlays. They work exactly the same for those two types.
 



<a name="load_modal_ads"></a>
### Loading modal advertisements

To ensure a good user experience, we require you to always preload modal advertisements before showing them. This way, your users won't see any loading delay after you decide that it's a good time to show an interstitial or overlay.


When you foresee that you might want to show an interstitial in the near future, trigger preloading via the `[JKYAffiliateManager preloadInterstitialWithCompletionBlock:]` method:

```objc
[[JKYAffiliateManager sharedManager] preloadInterstitialWithCompletionBlock:nil];
```

To preload an overlay, please use the analogue `[JKYAffiliateManager preloadOverlayWithCompletionBlock:]` method:

```objc
[[JKYAffiliateManager sharedManager] preloadOverlayWithCompletionBlock:nil];
```

Since this is an asynchronous operation, you can optionally pass a completion block to be notified when it has finished loading and whether loading was successful or not:

```objc
[[JKYAffiliateManager sharedManager] preloadInterstitialWithCompletionBlock:^(NSError *error) {
    if(nil == error) {
        // everything went fine
	 }
	 else {
	     // there was some issue
	 }
}];
```

The (optional) completion block will be called if preloading has either succeeded (in that case the `error` parameter is `nil`), or if an error has occurred. Alternatively, you can always check if there is a preloaded interstitial available via the `hasPreloadedInterstitial` method (or `hasPreloadedOverlay` resp. for overlays):

```objc
if([[JKYAffiliateManager sharedManager] hasPreloadedInterstitial]) {
	// do something (e.g. show the interstitial)
}
```

#### Important:
To not cause unnecessary (mobile) traffic for your users, you should only preload an advertisement
if you know that you will show it shortly after! Moreover, **preloaded advertisement will expire** after some time (the exact time should be considered an implementation detail, but expect "a few minutes").

Also, please note that you can only have one cached modal advertisement of each type at a time. Calling `preloadInterstitialWithCompletionBlock:` if there already is a preloaded interstitial won't have any effect (and likewise for overlays). You can, however, have one interstitial and one overlay cached simultaneously, in case you would need that.


<a name="show_modal_ads"></a>
### Showing modal advertisements

Once you have successfully preloaded a modal advertisement, you can show it in your app whenever you want. Showing a modal advertisement is a synchronous operation.

In the most simple case, this is as easy as:

```objc
[[JKYAffiliateManager sharedManager] showInterstitialWithError:nil];
```

This will show an interstitial with the default style:

**FIXME**
![Default interstitial style](wiki/images/interstitial_default_appearance.png)


or

```objc
[[JKYAffiliateManager sharedManager] showOverlayWithError:nil];
```

which will show an overlay with the default style:

**FIXME**
![Default overlay style](wiki/images/interstitial_default_appearance.png)



If you are interested in the outcome of showing the modal advertisement (that is, if it was successfully shown or not; and if not, why), you can inspect the return value and pass a reference to an `NSError *`:

```objc
NSError *error = nil;
if(![[JKYAffiliateManager sharedManager] showInterstitialWithError:&error]) {
    // there was some issue
    NSLog(@"Error showing interstitial: %@", [error localizedDescription]);
}
```




<a name="customize_modal_ads"></a>
### Customize appearance of modal advertisements

If you want, you can customize certain aspects of the appearance of interstitials and overlays, like the border color and width (interstitials only), background color (interstitials only), close button colors and the kind of animation used when presenting/dismissing the advertisement. Appearances are represented by instances of `JKYAFModalAdAppearance` and can be configured globally, as well as overridden when presenting a modal advertisement.

To configure a custom appearance globally, set the `defaultInterstitialAppearance` (or `defaultOverlayAppearance`) property on the `JKYAffiliateManager`:

```objc
JKYAFModalAdAppearance *appearance = [JKYAFModalAdAppearance defaultAppearanceForInterstitial];
appearance.borderColor = [UIColor whiteColor];
appearance.borderWidth = 2.0f;
appearance.backgroundColor = [[UIColor blackColor] colorWithAlphaComponent:0.7];
appearance.closeButtonCircleFillColor = [UIColor whiteColor];
appearance.closeButtonCrossColor = [UIColor blackColor];
appearance.animation = JKYAFModalAdAnimationPerspective;
[[JKYAffiliateManager sharedManager] setDefaultInterstitialAppearance:appearance];
```

This will cause all interstitials to fly in with a fancy 3D effect and to look like this:

**FIXME**
![Default interstitial style](wiki/images/interstitial_custom_appearance.png)

You can also specify a custom appearance individually when presenting a modal advertisement (example for overlays):

```objc
JKYAFModalAdAppearance *appearance = [JKYAFModalAdAppearance defaultAppearanceForOverlay];
appearance.animation = JKYAFModalAdAnimationZoom;
[[JKYAffiliateManager sharedManager] showOverlayWithAppearance:appearance error:nil];
```


Properties that you don't explicitly specify will fallback to their defaults. For a detailed list of all possible customizations (and their default values), please consult the [`JKYAFModalAdAnimation` API reference](http://jackymedia.github.io/jacky-affiliate-sdk-ios/Classes/JKYAFModalAdAnimation.html).


**Important: Please use custom appearances carefully. They are meant to improve the visual integration of advertisements into your app design, rather than to excessively style them.**



<a name="banners"></a>
## Banners

Apart from modal advertisements, Jacky provides banner advertisements. From an integration perspective, banner advertisements are very different from modal advertisements. Unlike modal advertisements, banners are usually placed at a fixed position in the UI, rather than presented modally at a specific time and for a limited duration.

The SDK provides a `JKYAFBannerView`, which is an opaque `UIView` subclass. It handles everything, from loading ads, to displaying and handling clicks on them - you just need to add it to your view hierarchy.

You can use it like any other view. When using it without Auto Layout, please make sure to give it a height of 50pt in portrait and 32pt in landscape. When using Auto Layout, these dimensions are represented by the banner view's intrinsic content size, so that you don't necessarily need explicit constraints for the size.
Of course, you can use Interface Builder to create a banner view in a Storyboard or XIB. Just create a `UIView` and set its custom class to `JKYAFBannerView`.

There are two configuration options for banners:

#### Content mode

Most HTML-based ads have a flexible width, thus they adapt to different screen sizes. However, image-based ads have a fixed size and may be smaller than your banner view on some devices. You can specify a content mode on your banner view via the `bannerContentMode` property to define how ads should be laid out horizontally within the available space (left, center, right and fill). The default is `JKYAFBannerContentModeFill`, which will fill the available horizontal space for HTML ads and center image ads.

For smaller ads, you can customize the color of the unused area of the banner view by setting the standard `backgroundColor` (inherited from `UIView`).


#### Ad rotation

By default, a banner view cycles ("rotates") through different advertisements in a predefined time interval. You can disable this behavior via the `rotatesAds` property.


<a name="misc"></a>
## Other helpful methods

### Control in-app AppStore screens

When the user taps on an ad that represents another iOS app, the Jacky SDK tries to show the corresponding AppStore page inside the affiliate app via a modal  [`SKStoreProductViewController`](https://developer.apple.com/library/ios/documentation/StoreKit/Reference/SKITunesProductViewController_Ref/SKStoreProductViewController.html), rather than switching to the iOS AppStore app. This has the advantage that your users won't need to leave your app and thus there is no risk that they won't return. However, if for some reason you prefer to open such links externally, you can disable the default behavior:

```objc
[JKYAffiliateManager sharedManager].allowInAppAppStoreScreen = NO;    // default is YES
```


### Query general ability to show advertisements

There are some preconditions for showing interstitials. These include things like the device (currently, only iPhone/iPod touch is supported), the iOS version (iOS7+ required) and whether everything has been initialized properly (especially the API key and secret). If you need to, you can always check if these preconditions are fulfilled:

```objc
if([[JKYAffiliateManager sharedManager] canShowInterstitials]) {
	// ...
}
```

**Important:** This method only checks the **general** ability to show advertisements, but does not tell anything about
the **specific** availability of ads. Thus, even if this method returns `YES`, it might very well happen that there is no
suitable ad available, and thus `showInterstitialWithCompletionBlock:` returns an error.


### Interface orientation considerations

The advertisements that are displayed in interstitials and overlays are orientation-dependent. When you preload a modal advertisement, the SDK will always load an advertisement suitable for the *current* interface orientation. Thus, if the user rotates the device between your calls to `preloadInterstitialWithCompletionBlock:` and `showInterstitialWithError:` (or the respective methods for overlays), the cached advertisement has the wrong orientation and you will receive a `JKYAffiliateErrorWrongAdvertisementOrientation` error. Triggering preloading again at this point will fix the issue.

However, to help you with this, the SDK can automatically detect orientation changes and refresh any cached interstitials for the new interface orientation. This behavior is turned on by default, but can be controlled via the `automaticallyReloadAdvertisementsOnOrientationChange` property on `JKYAffiliateManager`.

**Please note:** This only applies to modal ads. Banners will always load ads appropriate for the current interface orientation.


<a name="further_information"></a>
## Further information

Of course, we also have a [**full API reference**](http://jackymedia.github.io/jacky-affiliate-sdk-ios/).

