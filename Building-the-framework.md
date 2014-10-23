Here's how to build the framework.

First, you'll need to install Cocoapods. Here's the [Cocoapods getting started guide](http://guides.cocoapods.org/using/getting-started.html).

Then download the SDK, and install the dependencies. Run the following:

```
mkdir -p ~/dev/segmentio
cd ~/dev/segmentio
git clone https://github.com/segmentio/analytics-ios.git
cd analytics-ios
pod install
./scripts/cli/bin/cli build
```

If everything goes right, the Finder will open to a directory containing the built Analytics.framework.
