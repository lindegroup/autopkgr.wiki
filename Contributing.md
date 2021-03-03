AutoPkgr is written mostly in Objective-C. If you want to contribute code to AutoPkgr or build AutoPkgr from source on your own Mac, follow these steps:

## Install Xcode

Install [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?mt=12) from the App Store (or download from the [Apple developer center](https://developer.apple.com/)).

Once Xcode is installed, open Xcode and install the Command-Line Tools when prompted.

## Install CocoaPods

Install CocoaPods either via brew:

    brew install cocoapods

Or gem:

    sudo gem install cocoapods

## Clone AutoPkgr repository

Create a git clone of the AutoPkgr repository from GitHub at your desired location on disk:

    git clone https://github.com/lindegroup/autopkgr ~/Developer/autopkgr

## Install required pods

In Terminal, navigate to the repository and install the required pods:

    cd ~/Developer/autopkgr
    pod install; pod update

## Do a test build of the master branch

1. Open the __AutoPkgr.xcworkspace__ file in Xcode.

1. Make sure the build target is set to AutoPkgr > My Mac.

1. Click the Play button to start a new build.

## TODO: Unwritten steps

- Git branch flow and PR template
- How to run/write unit tests
- Release checklist
