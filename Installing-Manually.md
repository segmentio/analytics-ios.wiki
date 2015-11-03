There are two different ways to install the iOS SDK: via Cocoapods or manually by adding a `.framework` to your Xcode project. We **highly recommend** using Cocoapods, because you can create a build with specific integrations, and because it makes it easier to install and upgrade. We see much fewer support requests for customers who install via Cocoapods. To install via Cocoapods, check out the [iOS Quickstart](https://segment.io/docs/tutorials/quickstart-ios)!

If you can't use Cocoapods, here are the steps for installing manually:

  1. Download the [latest built SDK](https://github.com/segmentio/analytics-ios/releases/download/2.0.7/Analytics-2.0.17.zip), and unzip the zip file.

  2. Drag the unzipped `Analytics.framework` folder into the Frameworks section of your XCode project.

  3. Open your project's Build Settings, search for "Other Linker Flags" and add the flag `"-ObjC"` (without a `"-l"`) if you don't have it already.

  ![iOS how add -ObjC flat to build settings](https://i.cloudup.com/Yd41vt0QNg.png)

  4. Dependencies: open your project's Build Phases and add the following frameworks by copy-pasting each framework name:

    - Foundation.framework
    - AVFoundation.framework
    - CoreMedia.framework
    - CoreData.framework
    - CoreLocation.framework
    - Security.framework
    - SystemConfiguration.framework
    - CoreTelephony.framework
    - CoreBluetooth.framework
    - UIKit.framework
    - QuartzCore.framework
    - libsqlite3.dylib
    - libz.dylib
    - libicucore.dylib
    - libstdc++.dylib

Note: The reason for the high number of dependencies is because the static/manually installed library has to include the dependencies of every bundled integration. By using Cocoapods and building specific integrations you:

  - Will have less dependencies that need to be built!
  - Won't have to worry about configuring this!

![iOS how to add a framework to a project in xcode](https://i.cloudup.com/j626lLnfM8.png)

Once you've installed the framework, just import the header file:

```objective-c
#import <Analytics/Analytics.h>
```

... and initialize the shared instance of `Analytics` in your app delegate's `application:didFinishLaunchingWithOptions:` method:

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // If you want to see debug logs from inside the SDK.
    [SEGAnalytics debug:YES];

    // Setup the Analytics shared instance with your project's write key
    [SEGAnalytics setupWithConfiguration:[SEGAnalyticsConfiguration configurationWithWriteKey:@"YOUR_WRITE_KEY"]];

    // YOUR OTHER APP LAUNCH CODE HERE....
    return YES;
}
```

The framework will increase the size of your app by about 10 MB (if you build every integration). The current app store limit over an LTE network is 100 MB.

[Let us know](mailto:friends@segment.io) if you run into any building issues.
