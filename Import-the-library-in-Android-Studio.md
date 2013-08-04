To import the library to Android Studio, there is two methods that can (or cannot) work. The first one worked for me, but when I tried the second, it didn't work, but I leave it anyway, to give you a hint of what to do if it doesn't work!

##Method 1:
1. Open your project in Android Studio
2. Download the library (using Git, or a zip archive to unzip)
3. Create a folder "subProject" in your project
4. Copy and paste the FreemiumLibrary folder to your subProject folder
5. On the root of your project directory create/modify the settings.gradle file. It should contain something like the following:
```
include 'MyApp', ':subProject:FreemiumLibrary'
```
6. gradle clean & build/close the project and reopen/re-import it.
7. Edit your project's build.gradle to add this in the "depencies" section:
```
dependencies {
//...
    compile project(':subProject:FreemiumLibrary')
}
```
11. Edit your App Activities to extend AdsFragmentActivity instead of Activity.
12. Edit the library if you want to [use it with ActionBarCompat](https://github.com/MagicMicky/FreemiumLibrary/wiki/Tips#use-freemiumlibrary-with-actionbarcompat)

##Method 2:
1. Open your project in Android Studio
2. Download the library (using Git, or a zip archive to unzip)
3. Go to File > Import Module and import the library as a module
4. Go to File > Project Structure > Modules
5. Locate your main project module, click on it. It should have a few android libraries such as support-v4 etc.
6. Click on the more on the left green "+" button > Module dependency
7. Select "Freemium Library" (not Freemium Library Project)
8. Modify your App Activities to extend AdsFragmentActivity instead of Activity.
9. Modify the library if you want to [use it with ActionBarCompat](https://github.com/MagicMicky/FreemiumLibrary/wiki/Tips#use-freemiumlibrary-with-actionbarcompat)