# 1. Parameters in script
**ANDROID** = Path to the android directory starting from the BadgeScript folder

**ANDROID_FILE_START** = How to file icon filename start (leave blank to copy all mipmap files)

**ANDROID_FLAVOR** = The flavor the badge will be applied to


**IOS** = Path to the iOS directory starting from the BadgeScript folder, going to the xcassets folder

**IOS_FILE_START**= ow to file icon filename start (leave blank to copy all files)

**IOS_ICON_SET** = Name of the icon set

**IOS_SCHEME** = The scheme/build configuration name

**FASTLANE_LANE** = The name of the fastlane lane to use

# 2. Usage
1. Configure the variables in “1. Configuration” and FASTFILE.
2. run the script

If you get new icons, place them in the original mipmap/appicon folder (not in the flavor/scheme name you chose!) and run the script again.

# 3. How it works
BadgeScript copies the original icon files to the flavor/scheme folders and then adds a badge to them.

Make sure you have a flavor and scheme setup in your Android/iOS project with the appropriate name (see examples in 4 and 5).

# 4. Android flavor example
Use the debug build type (or any other name)
```
buildTypes {
    debug {
        debuggable true
    }
}
```

Copy the default main/res/mipmap-* folders to debug/res/mipmap-*

Note: Android drawable xml icons will be used instead of the bitmap icons!

# 5. iOS scheme example
Full info:
https://engineering.circle.com/different-app-icons-for-your-ios-beta-dev-and-release-builds-af4d209cdbfd

In short:
- Create a Debug (or different name) build configuration
- Create a Debug scheme that uses the Debug build configuration
- Add user-defined setting in target build settings called “BUNDLE_ID_SUFFIX”
- BUNDLE_ID SUFFIX values: Debug = .Debug, Release = leave empty, Test = .test, …
- Go to Asset Compiler - Options and find Asset Catalog App Icon Set Name

Set the value to 
> AppIcon${BUNDLE_ID_SUFFIX}
- In your xcassets, create an App Icon set for each category.

Debug: AppIcon.Debug

Test: AppIcon.Debug

Release: AppIcon (so no .*** here!)

Make sure you copy the Contents.json of the original appiconset your new appiconset folder(s) so the icons load in to the icon set.
…

# 6. Configure your fastlane Fastfile
- Replace paths so they fit your project, starting at where the script is located
- Do not forget to replace the flavor/scheme name

```
lane :debugMyApp do
  add_badge(
   glob: "/Android/app/src/debug/res/mipmap-*dpi/*.{png,PNG}", alpha:true)
add_badge(
   glob: "/iOS/BadgeApp/BadgeApp/Assets.xcassets/AppIcon.Debug.appiconset/*.{png,PNG}", alpha:true)
end
```