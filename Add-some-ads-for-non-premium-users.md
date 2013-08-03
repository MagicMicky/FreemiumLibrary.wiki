After extending AdsFragmentActivity, you can use a few methods to set up some ads.

First of all, you can give your ads id using the following method
```
this.setAdUnitId("omgmykey");
```

And use this method to set up the ads
```
this.setDoAdsForNonPremium(true, R.id.adView, true);
```

The true means that you want some ads for non premium users, the second parameters is the viewgroup that will contain the ads, and the third one is whether or not you want an upgrade link on failure.

You can set the view for this upgrade link using the following method:
```
this.setAdsViewReplacement(myCustomView);
```

You can also set up your test devices for your ads using the following `setTestDevice()` method as follows

```
Set<String> testDevices = new HashSet<String>();
testDevices.add("0E557AC2944D4369AAFD4EA392B2274C");
testDevices.add("D5FB2547F150FC4EA66A7234ECA423C2");
testDevices.add("13065113B2B4B813D307F763A2A69105");
testDevices.add("A56AB84A664783F4A3D5249C058FBCCE");
testDevices.add("F3E066E5E4928CAC97BDB9B619FA29F9");
testDevices.add("8BE348CB7AEB8287B0D26520511A2ED3");
this.setTestDevice(testDevices);
```

