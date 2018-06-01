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

If you get new icons, place them in the original mipmap/appicon folder (not in the beta or the flavor/scheme name you chose!) and run the script again.

We will name the flavours/schemes “beta” in these examples.

# 3. How it works
BadgeScript copies the original icon files to the “beta” flavor/scheme folders and then adds a “BETA” badge to them.

Make sure you have a flavor and scheme setup in your Android/iOS project with the appropriate name (see examples in 6 and 7).

# 4. Prerequisites
These prerequisites need to be installed on your system only once
> Homebrew

> Homebrew: rbenv

> Homebrew: ruby-build

> Homebrew: fastlane

> rbenv: 2.4.1

> fastlane: badge

# 5. Steps to install prerequisites
> /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

> xcode-select --install

> ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
> brew update

> brew install openssl

> brew install rbenv

> brew install ruby-build

> rbenv init

> RUBY_CONFIGURE_OPTS="--with-lib-dir=$(brew --prefix openssl)/lib --with-include-dir=$(brew --prefix openssl)/include" rbenv install 2.4.1

> rbenv global 2.4.1


Add following lines to $HOME/.bash_profile, this way the system ruby is masked:
> export PATH="$HOME/.rbenv/bin:/usr/local/opt/openssl/bin:$PATH"

> eval "$(rbenv init -)"

**Reboot your machine**

> gem update

> gem install fastlane

> fastlane add_plugin badge

# 6. Android flavor example
```
buildTypes {
    beta {
        debuggable true
    }
}
```

Copy the default main/res/mipmap-* folders to beta/res/mipmap-*

Note: Android drawable xml icons will be used instead of the bitmap icons!

# 7. iOS scheme example
Full info:
https://engineering.circle.com/different-app-icons-for-your-ios-beta-dev-and-release-builds-af4d209cdbfd

In short:
- Create a Beta build configuration
- Create a Beta scheme that uses the Beta build configuration
- Add user-defined setting in target build settings called “BUNDLE_ID_SUFFIX”
- BUNDLE_ID SUFFIX values: Beta = .beta, Release = leave empty, Test = .test, …
- Go to Asset Compiler - Options and find Asset Catalog App Icon Set Name
Set the value to AppIcon${BUNDLE_ID_SUFFIX}
- In your xcassets, create an App Icon set for each category.
Beta: AppIcon.beta
Test: AppIcon.test
Release: AppIcon (so no .*** here!)
…

# 8. Configure your fastlane Fastfile
- Replace the beta in the paths (glob) by your chosen scheme/flavor name
- Adjust the paths (glob) to fit your project name and structure

```
lane :beta do
  add_badge(
   glob: "/move-to-cure-android/app/src/beta/res/mipmap-*dpi/*.{png,PNG}")
add_badge(
   glob: "/move-to-cure-ios/MoveToCure-iOS/Assets.xcassets/AppIcon.beta.appiconset/*.{png,PNG}")
end
```

The fastfile is in the fastlane folder included in this zip, place the folder in the root of your project with the script.
￼