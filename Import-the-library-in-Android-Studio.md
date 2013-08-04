To import the library to Android Studio, you need to do the following:

1. Open your project on Android Studio
2. Download the library (using Git, or a zip archive to unzip)
3. Go to File > Import Module and import the library as a module
4. Go to File > Project Structure > Modules
5. Locate your main project module, click on it. It should have a few android libraries such as support-v4 etc.
6. Click on the more on the left green "+" button > Module dependency
7. Select "Freemium Library" (not Freemium Library Project)
8. Modify your App Activities to extend AdsFragmentActivity instead of Activity.
9. Modify the library if you want to [use it with ActionBarCompat](https://github.com/MagicMicky/FreemiumLibrary/wiki/Tips#use-freemiumlibrary-with-actionbarcompat)
10. ????
11. PROFIT!
