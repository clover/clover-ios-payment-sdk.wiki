> [!NOTE]
> Updated as of SDK version 1.1.2

> [!IMPORTANT]
> Valid for United States only

# Overview

In this quick start guide, we will learn to quickly take a payment using the iOS Clover Payment SDK and your Clover Go Mobile Credit Card Reader.

# Prerequisites

- Read [Overview of the Clover Platform](https://docs.clover.com/docs/clover-architecture)
- Set up a [developer account](https://sandbox.dev.clover.com/developer-home/create-account) (including your test merchant settings)
- Order a [Clover Developer Kit (Dev Kit)](https://cloverdevkit.com/) and [set it up](https://www.clover.com/en-US/help/set-up-hardware)
- Installed Xcode 14 or higher
- Installed CocoaPods
- iOS Device (iOS 14+)
- iOS Developer Account
- [CloverPayments SDK](https://cocoapods.org/pods/CloverPayments)

# Gotchas 
> [!NOTE] 
> The SDK cannot perform the bluetooth functions it was designed for through simulator, since Apple doesn't permit bluetooth simulation therein. As such, you'll need a physical iPhone or iPad to test communications with a Clover device. You can build, launch, initialize, and login with our SDK in the simulator, but any Clover Go device operations are not possible on the simulator.

> [!IMPORTANT]
> ReactNative is not officially supported. However, you may still be able to use this SDK if you're familiar with consuming native Swift XCFrameworks (via CocoaPods) in a ReactNative application.

> [!TIP]
> Several operations on your Clover Card Reader require at least 30% battery to complete. Charge your device while you configure your iOS project using the instructions in this guide.

//TODO: come back and setup these links to be correct
# Setup Steps
* [Step 1: Create your test app at Clover Developer Home](#step-1-create-your-test-app-at-clover-developer-home)
* [Step 2: Create your iOS App and import the SDK](#step-2-create-your-ios-app-and-import-the-sdk)
* [Step 3: Configure OAuth](https://confluence.corp.clover.com/pages/viewpage.action?pageId=142475814#id-1.1.0QuickStartGuide(iOS)-Step3:ConfigureOAuth)
* [Step 4: Configure the SDK](https://confluence.corp.clover.com/pages/viewpage.action?pageId=142475814#id-1.1.0QuickStartGuide(iOS)-Step4:ConfiguretheSDK)
* [Step 5: Scan for Devices and Connect](https://confluence.corp.clover.com/pages/viewpage.action?pageId=142475814#id-1.1.0QuickStartGuide(iOS)-Step5:ScanforDevicesandConnect)
* [Step 6: Take a Payment](https://confluence.corp.clover.com/pages/viewpage.action?pageId=142475814#id-1.1.0QuickStartGuide(iOS)-Step6:TakeaPayment)

## Step 1: Create your test app at [Clover Developer Home](https://stg1.dev.clover.com/developer-home)
1. Click "Create App" and follow the instructions provided.  Use the following settings as a baseline for your test app.
   1. App Type: REST Clients
   1. Requested Permissions: All On
   1. REST Configuration:
      1. Site URL: Location where your apple-app-site-association file will be hosted.
      1. Default OAuth Response: Code (note Code and Token responses are both supported, however Code responses provide an extra level of security and should be used exclusively in production)
   1. Ecommerce Settings: Integrations Enabled: API
1. Note the APP ID and APP Secret, entered in the configuration for the iOS app in later steps.

## Step 2: Create your iOS App and import the SDK


1. In Xcode, create a new iOS App project titled "Go SDK Intro"
  - Interface: Storyboard
  - Language: Swift
2. Verify that the Project Format is set to Xcode 13.0-compatible (or greater)
3. Close your new project
4. In a terminal window, navigate to the folder containing your project

```bash
    pod init
    open -a Xcode Podfile
```

5. Overwrite the contents of the podfile with:
```ruby
  platform :ios, '14.0'
  workspace 'Go SDK Intro'
  use_frameworks!
   
  # ignore all warnings from all pods
  inhibit_all_warnings!
   
  target 'Go SDK Intro' do
    pod 'CloverPayments'
     
    post_install do |installer|
      installer.pods_project.targets.each do |target|
        if target.name == 'RxSwift' || target.name == 'iOSDFULibrary'
          target.build_configurations.each do |config|
            config.build_settings['BUILD_LIBRARY_FOR_DISTRIBUTION'] = 'YES'
            config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = ['14.0']
          end
        end
      end
    end
  end

```

5. Still in the terminal, run the following commands to install the Pod and open the resulting workspace in Xcode

```bash
  pod install
  open -a Xcode Go\ SDK\ Intro.xcworkspace
```