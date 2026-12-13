# TapApplePayKit-iOS

A SDK that provides an interface to show, process and authorize Pay in your app.

[![Platform](https://img.shields.io/cocoapods/p/TapThemeManager2020.svg?style=flat)](https://github.com/Tap-Payments/TapThemeManger-iOS)
[![CocoaPods Compatible](https://img.shields.io/cocoapods/v/TapApplePayKit-iOS.svg?style=flat)](https://img.shields.io/Tap-Payments/v/TapApplePayKit-iOS)


![Tap Apple Pay Kit Demo](demo.gif)

- [Requirements](#requirements)
- [Installation](#installation)
  - [Using more than one Tap SDK](#using-more-than-one-tap-sdk)
- [iOS 17.0+](#ios-170)
- [Features](#features)
- [Models](#models)
- [Controllers](#controllers)
- [Examples](#examples)

## Requirements

To use the SDK the following requirements must be met:

| | Version |
|---|---|
| Latest release | **1.0.35**, with Swift Package Manager or with CocoaPods from [Tap's spec repo](#podfile). CocoaPods trunk, which became read-only in December 2026, stops at **1.0.34**. |
| Minimum iOS | 15.0 |
| Xcode | 15 or later |



## Installation

### Using more than one Tap SDK

> [!IMPORTANT]
> If your app also uses Card-iOS or Checkout-IOS, add all of Tap's SDKs the same way: all with Swift Package Manager, or all with CocoaPods. All three use `TapCardVlidatorKit-iOS`, so with a mix the app gets it twice.

------

### Installation with CocoaPods

[CocoaPods](http://cocoapods.org/) is a dependency manager, which automates and simplifies the process of using 3rd-party libraries in your projects.
You can install it with the following command:

```
$ gem install cocoapods
```

### Podfile

CocoaPods trunk became read-only on 2 December 2026, so new TapApplePayKit-iOS versions are published to Tap's own spec repo, [Tap-Payments/PodSpecs](https://github.com/Tap-Payments/PodSpecs). List it at the top of your `Podfile` together with trunk: naming any source turns off the default one, and the other pods still come from trunk.

```ruby
source 'https://github.com/Tap-Payments/PodSpecs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '15.0'
use_frameworks!

target 'MyApp' do
    
    pod 'TapApplePayKit-iOS'

end
```

Then, run the following command:

```
$ pod install --repo-update
```

| Podfile sources | TapApplePayKit-iOS you get |
|---|---|
| Tap spec repo and trunk, as above | **1.0.35**, the latest |
| None (trunk only) | 1.0.34, the last version on trunk |

Some of its pods still declare iOS 11 or 12 while their dependencies require iOS 15, so on Xcode versions that accept those targets the build can fail with `compiling for iOS 12.0, but module '...' has a minimum deployment target of iOS 15.0`. Raise every pod to iOS 15 in your `Podfile`:

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      if config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'].to_f < 15.0
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      end
    end
  end
end
```

### Installation with Swift Package Manager

In Xcode choose File → Add Package Dependencies, enter `https://github.com/Tap-Payments/TapApplePayKit-iOS.git`, choose **Up to Next Major Version** from `1.0.35`, and add the `TapApplePayKit_iOS` library. No extra setup is needed.

## iOS 17.0+

---------

You may face the build error `error while build iOS app in Xcode : Sandbox: rsync.samba (13105) deny(1) file-write-create` . to solve it please disable the field `ENABLE_USER_SCRIPT_SANDBOXING` in project's build settings.

## Features

------

`TapApplePayKit` provides extensive ways for utilising Pay in your application with ease:

- Using Tap Apple Pay Button:

  - On the shelf customisble Apple pay button.
  - Handles Apple payment authorization and processing.
  - Theme, title and corner radius are customisable.
  - <img src="https://i.ibb.co/2t4x2YV/Simulator-Screen-Shot-i-Phone-11-2020-04-15-at-09-50-17.png" alt="Simulator-Screen-Shot-i-Phone-11-2020-04-15-at-09-50-17" style="zoom:50%;" />

- Using your UI:

  - You can start `TapApplePayKit`  from your own UI at the point you see convient.

  - Will handle Apple pay authorization.

  - Will delegate back the Apple Pay processing result.

    

  Making it one of the most inclusive pods in the market, yet one of the easiest to integrate with.

## Models

This section will descripe the models used within the kit. This is an important introduction to understand how to utilise and use the kit.



### TapApplePayPaymentNetwork

This an expressive enum to wrap PKPaymentNetwork. Following are the supported cases stating if any of them require a minimum iOS version

*Swift*:

```swift
case Amex
case CartesBancaires
case Discover
case Eftpos
case Electron
@available(iOS 12.1.1, *)
case Elo
case idCredit
case Interac
case JCB
@available(iOS 12.1.1, *)
case Mada
case Maestro
case MasterCard
case PrivateLabel
case QuicPay
case Suica
case Visa
case VPay
@available(iOS 18.4, *)
case Jaywan

```



### TapApplePayStatus

This enum is a wrapper to indicate the current device/user status to deal with Apple Pay.

*Swift*:

```swift
 /// This means the current device/user has Apple pay activated and a card belongs to the given payment networks
    case Eligible
    /// This means the current device/user has Apple pay activated but has no card belongs to the given payment networks
    case NeedSetup
    /// This means the current device/user cannot use Apple pay from Apple
    case NotEligible
```



### TapApplePayButtonType

This enum is an expresive wrapper of PKPaymentButtonType to define the type/context of the TapApplePayButton, this will effect the title on the button

*Swift*:

```swift
 /// Title : Pay
    case AppleLogoOnly
 /// Title : Buy with Pay
    case BuyWithApplePay
 /// Title : Setup Pay
    case SetupApplePay
 /// Title : Pay with Pay
    case PayWithApplePay
 /// Title : Donate with Pay
    case DonateWithApplePay
 /// Title : Checkout with Pay
    case CheckoutWithApplePay
 /// Title : Book with Pay
    case BookWithApplePay
 /// Title : Subscribe with Pay
    case SubscribeWithApplePay
```



### TapApplePayButtonType

This enum is an expresive wrapper of PKPaymentButtonStyle to define the style of the TapApplePayButton

*Swift*:

```swift
 /// Full black with white title
    case Black
/// Full white with black title
    case White
/// Full white with black border and black title
    case WhiteOutline
```



### TapApplePayToken

A class to represent TapApplePayToken model. This wraps the PKPaymentToken and will be used in the DataSource for `TapApplePayKit` . 

Also, it converts the raw  PKPaymentToken data to string and json and are publically accessible.

*Swift*:

```swift
 /**
     Create TapApplePayToken object with an apple payment token
     - Parameter rawAppleToken: This is the raw apple token you want to wrap. All other representations will be converted automatically
     */
    public init(with rawAppleToken:PKPaymentToken)
```



### TapApplePayRequest

The class that represents the request details that identefies the transaction and to be filled by the datasource of `TapApplePayKit` .  The app will have to pass mandatory information to fulfil Pay requirements.



*Swift*:

```swift
/**
     Creates a Tap Apple Pay request that can be used afterards to make an apple pay request
     - Parameter countryCode: The country code where the user transacts default .US
     - Parameter currencyCode: The currency code the transaction has default .USD
     - Parameter paymentNetworks:  The payment networks you  want to limit the payment to default [.Amex,.Visa,.Mada,.MasterCard]
     - Parameter var paymentItems: What are the items you want to show in the apple pay sheet default  []
     - Parameter paymentAmount: The total amount you want to collect
     - Parameter applePayMerchantID: The apple pay merchant identefier default ""
     **/
    public func build(paymentNetworks:[TapApplePayPaymentNetwork] = [.Amex,.Visa,.MasterCard], paymentItems:[PKPaymentSummaryItem] = [], paymentAmount:Double,currencyCode:TapCurrencyCode = .USD,applePayMerchantID:String,merchantCapabilities:PKMerchantCapability = [.credit,.debit,.emv,.threeDSecure])
```



## Controllers

This section descripes the actual controllers that your app will be dealing with. The controller is different based on the integration mode the app utilises. Whether using our TapApplePayButton or starting the kit from your own UI.



### TapApplePayButton

`TapApplePayKit` provides a from the shelf UIView that will show Apple Pay button to the user. The button will handle himself and will start and process Apple payment when clicked.

The button provides ways to customise its look and a datasource protocol to fill in the required data to start Apple pay process. Also it provides a delegate protocol to pass back to your app the parsed apple payment token when the user authorizes the payment.

*Datasource, Swift*:

```swift
/// Data source to provide needed data for the apple pay button to start the apple authorization process
@objc public protocol TapApplePayButtonDataSource {
    /// This s the Tap wrapper of Apple pay request and it is a must to be correctly filled before firing Apple pay request
    var tapApplePayRequest:TapApplePayRequest { get }
}
```

*Delegate, Swift*:

```swift
/// Delegate of methods Tap Apple Pay will use to pass back the results of the authorization process
@objc public protocol TapApplePayButtonDelegate {
    /**
     This method will be called once the authprization happened
     - Parameter appleToken: The correctly and authorized tokenized payment data from Apple Pay kit
     */
    func tapApplePayFinished(with tapAppleToken:TapApplePayToken)->()
}
```

After setting its frame as any normal UIView, you can setup it to provide a customised look as needed by your app as follows:

*Swift*:

```swift
/**
     Method to configure the tap apple pay button
     - Parameter tapApplePayButtonClicked: Inform when the apple pay button is clicked so you can do any logic if you want
     - Parameter buttonType: The type/title to show for the Apple pay button
		 - Parameter buttonStyle: The UI style you want to apply to the button
     */
    public func setup(tapApplePayButtonClicked:((TapApplePayButton)->())? = nil,buttonType:TapApplePayButtonType = .AppleLogoOnly, buttonStyle:TapApplePayButtonStyleOutline = .Black)
```

You can also set a custom corner radius on the button at any time:

*Swift*:

```swift
/// Corner radius applied to the Apple Pay button. Default is 0 (no rounding).
public var cornerRadius: CGFloat

// Example: apply a corner radius of 12 points
tapApplePayButton.cornerRadius = 12
```

### TapApplePay

`TapApplePayKit` provides an interface to start the Apple pay authorisation process based on an event within your own UI.

Use this whenever you want to use your own UI and want to start apple pay process at a certain point of your app's flow. As easy as possible without the need for any datasource or delegates implementation using block based development.

To start the payment process with one line call as follows:

*Swift*:

```swift
/**
     Public interface to be used to start Apple pay athprization process without the need to include out Tap APple Pay button
     - Parameter tapApplePayRequest: The Tap apple request wrapper that has the valid data of your transaction
     - Parameter tokenized: The block to be called once the user successfully authorize the payment
     - Parameter onErrorOccured: The block to call whenever there's an issue showing apple pay sheet
     - Parameter onCancelled: The block to be called when the user cancels the payment
     - Parameter onPresented: (Optional) The block to be called once the Apple Pay sheet is presented to the user
     */
    public func authorizePayment(for tapApplePayRequest:TapApplePayRequest, tokenized:@escaping ((TapApplePayToken)->()), onErrorOccured: @escaping((TapApplePayRequestValidationError)->()), onCancelled: @escaping () -> (), onPresented: ((Bool) -> Void)? = nil)

```



## Examples

### Setup the Apple Pay kit with your merchant data

This is a mandatory step for the SDK to work. You have to make sure you call this function with the correct details and only proceed with the SDK onSuccess. This function connects your app to Tap payments and verify all the provided details.

```swift
/**
    /// The apple pay request that holds the merchant and the transaction details
     var myTapApplePayRequest:TapApplePayRequest = .init()

    // First define your environment
    TapApplePay.sdkMode = .production
    // Second define your transaction & merchant details
    myTapApplePayRequest.build(paymentAmount: 10, merchantID: "merchant.tap.gosell")
        myTapApplePayRequest.build(paymentNetworks: [.Mada,.Visa,.MasterCard], paymentItems: [], paymentAmount:10, currencyCode: .SAR,merchantID:"merchant.tap.gosell",     merchantCapabilities: [.capability3DS,.capabilityCredit,.capabilityDebit,.capabilityEMV])

     Call this method before showing the controller that will use the Apple pay. Without correctly setupping the SDK, it will not work afterwards
     - Parameter merchantKey : The public keys you get for sandbox and production from Tap integration team
     - Parameter merchantID: The tap merchant identefier default ""
     - Parameter onSuccess : A callback whenever it is correctly setupped, meaning the backend responded with session token and this merchant has apple pay enabled
     - Parameter onErrorOccured: A callback to indicate what error did we face while trying to setup the SDK
     - Parameter tapApplePayRequest: The apple pay request passed by the merchant the includes the details of his required order
     */
	TapApplePay.setupTapMerchantApplePay(merchantKey: .init(sandbox: "pk_test_xxxx", production: "pk_live_xxxx"), merchantID:"XXX", onSuccess:  {
            DispatchQueue.main.async {
                //self.loadingIndicator.isHidden = true
                //self.navigationController?.pushViewController((self.storyboard?.instantiateViewController(withIdentifier: "ViewController"))!, animated: true)
            }
        }, onErrorOccured: { error in
            let alertView:UIAlertController = .init(title: "Error occured", message: "We couldn't process your request. \(error ?? "")", preferredStyle: .alert)
            alertView.addAction(.init(title: "Cancel", style: .cancel))
            self.present(alertView, animated: true)
            self.loadingIndicator.isHidden = true
        }, tapApplePayRequest: myTapApplePayRequest)
```

### Starting the KIT from within your UI

*Swift*:

```swift
import TapApplePayKit_iOS
import PassKit
import enum CommonDataModelsKit_iOS.TapCountryCode
import enum CommonDataModelsKit_iOS.TapCurrencyCode

// Prepare the needed parameters, to adjust them once you need to start the process
let myTapApplePayRequest:TapApplePayRequest = .init()
let tapApplePay:TapApplePay = .init()
// Set your tap keys if you need to generate TAP token for apple pay raw token
TapApplePay.secretKey = .init(sandbox: "pk_test_Vlk842B1EA7tDN5QbrfGjYzh", production: "pk_live_UYnihb8dtBXm9fDSw1kFlPQA")
// Set your sdk environment if you need to generate TAP token for apple pay raw token
TapApplePay.sdkMode = .sandbox
	
// Fill in the required data for your transaction to the TapApplePayRequest object
myTapApplePayRequest.build(paymentNetworks: [.Amex,.Visa,.MasterCard], paymentItems: [PKPaymentSummaryItem(label: "My Best Seller", amount: 10)], paymentAmount: 10, currencyCode: .USD, merchantID:"merchant.tap.gosell")
// PS : you can use the default parameters and just pass the amount and merchant id as follows:
myTapApplePayRequest.build(paymentAmount: 10, merchantID: "merchant.tap.gosell")


// Then you can start the payment authorization process with one call whenever you. want as follows
// Basic usage (without onPresented callback):
tapApplePay.authorizePayment(for: myTapApplePayRequest, tokenized: { [weak self] (token) in
	print("I can do whatever i want with the result token")
}, onErrorOccured: { error in
	print("Error occurred: \(error.TapApplePayRequestValidationErrorRawValue())")
}, onCancelled: {
	print("Payment cancelled by user")
})

// Or with the optional onPresented callback:
tapApplePay.authorizePayment(for: myTapApplePayRequest, tokenized: { [weak self] (token) in
	print("I can do whatever i want with the result token")
}, onErrorOccured: { error in
	print("Error occurred: \(error.TapApplePayRequestValidationErrorRawValue())")
}, onCancelled: {
	print("Payment cancelled by user")
}, onPresented: { [weak self] (isPresented) in
	print("Apple Pay sheet presented: \(isPresented)")
})
```



### Utilizing TapApplePayButton

*Swift*:

```swift
import TapApplePayKit_iOS
import enum CommonDataModelsKit_iOS.TapCountryCode
import enum CommonDataModelsKit_iOS.TapCurrencyCode

// Prepare the needed parameters, to adjust them once you need to start the process
let myTapApplePayRequest:TapApplePayRequest = .init()
let tapApplePay:TapApplePay = .init()
// Create the TapApplePayButton by providing the bounds if the uiview holder inside your layoutu
let tapApplePayButton = TapApplePayButton.init(frame: tapApplePayButtonHolder.bounds)

// Then we need to setup the button to provide the needed UI customisation, you can use the default or provide yours.

tapApplePayButton.setup(tapApplePayButtonClicked: { (clickedTapApplePayButton:TapApplePayButton) in
            print("A Tap apple pay button was clicked !")
        }, buttonType: .PayWithApplePay, buttonStyle: .Black)
// PS : You can use the default values and just call:
tapApplePayButton.setup()
// Optionally set a corner radius (default is 0)
tapApplePayButton.cornerRadius = 12
// Add the Button to your UI
tapApplePayButtonHolder.addSubview(tapApplePayButton)

// Provide the data source and the delegate protocols
tapApplePayButton.dataSource = self
tapApplePayButton.delegate   = self


// Implement the delegates and the data sources needed methods
extension ViewController:TapApplePayButtonDataSource,TapApplePayButtonDelegate {
  // You have to return the TapApplePayRequest which we defined up, to start the apple pay process
    var tapApplePayRequest: TapApplePayRequest {
        return myTapApplePayRequest
    }
    
    func tapApplePayFinished(with tapAppleToken: TapApplePayToken) {
        print("I can do whatever i want with the result token")
    }
}
```

