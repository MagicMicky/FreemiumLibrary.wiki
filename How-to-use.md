To use this library, you first need to extend AdsFragmentActivity instead of the simple FramgentActivity. Then, on your onCreate or onResume(), you can personalize what you want to use:
* [Add some ads when the user is not premium](https://github.com/MagicMicky/FreemiumLibrary/wiki/Add-some-ads-for-non-premium-users)
* [Show an upgrade button in the drawer menu](https://github.com/MagicMicky/FreemiumLibrary/wiki/Add-an-upgrade-link-in-the-app's-drawer)
* [Show a premium button in the ActionBar Menu](https://github.com/MagicMicky/FreemiumLibrary/wiki/Add-a-link-to-upgrade-on-the-ActionBar's-menu).
* [Hide some features to non-premium users](https://github.com/MagicMicky/FreemiumLibrary/wiki/Hide-some-features-to-non-premium-users)

But first, you will need to do two things : set up your premium package id using the following method:
```
this.setPremiumPackageSKU("premium_package");
```

And set up your Your application's public key, encoded in base64. 
```
this.setAppPublicKey("longsentenceofweirdlettersandnumb3rs");
```

You can find your app's base64-encoded public key in your application's page on Google Play Developer Console. Note that this is NOT your "developer public key".


## WARNING:
**This library might not be safe for your need. It suits easily mine, but doesn't use the "developers payload" (that is advised by Google)**
This answer on StackOverflow says that the developer's Payload field isn't mandatory if you don't have custom server to deal with the user's purchase ids. This is why it isn't implemented in this 'simple' library