# CHANGELOG

This project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [1.9.0]

### Enhancements
- Add `HPKit.sharedSDK.setBanner(banner:)` to show a customizable banner above (default) or below the chat header
  - Can be called at any time, including while the chat is open; pass an empty dictionary to hide the banner
  - A tap opens the banner `link` like other chat links (respects `handleLink`) and sends `HAPTIK_BANNER_CLICKED` to `HPKitEvent(data:)`
  - The banner is cleared on `logout()`

## [1.8.3]

### Enhancements
- Add redirection support for universal links

## [1.8.2]

### Enhancements
- Optimize memory management

## [1.8.1]

### Bugs
- Fix crash on image upload (iOS 15)

## [1.8.0]

### Enhancements
- Add Swift Package Manager Support

## [1.7.1]

### Enhancements
- Support for Xcode 16
- Add support for Inspectable Logs in Safari
- Add Support for Swift UI

## [1.6.0]

### Enhancements
- Implement apples privacy info

## [1.5.1]

### Enhancements
- Implement new XDK supporting CORSE settings

## [1.5.0]

### Enhancements
- Remove CSS Caching
- Add `customCss` param in `HPCustomBuilder`

## [1.4.0]

### Enhancements
- Remove `SSZipArchive` dependency  

## [1.3.0]

### Enhancements
- Optimized xdk 

## [1.2.5]

### Enhancements
- Add hideWelocomeMessage parameter in setLaunchMessage 

## [1.2.4]

### Enhancements
- Add handleLink initSetting-release issue

## [1.2.2]

### Enhancements
- Add bot background color


## [1.2.1]

### Enhancements
- Add support for call and email links

## [1.2.0] 

### Feature
- add external events for client app
- add skip option for launch message

## [1.1.2] 

### Enhancements
- add `clearLaunchMessage()`

## [1.1.1] 

### Enhancements
- initializeLanguage as optional

## [1.1.0] - (26/09/2022)

### Enhancements
- Add isActive public property

## [1.0.0] - (08/09/2022)

### Enhancements
- add support for change language feature
- add support for `skip-signup-chat-history`

## [0.3.1] - (22/08/2022) 

### Enhancements
- add close callback
- add `clean` method

## [0.3.0] - (13/06/2022) 

### Feature
- add user data sync functionality


## [0.2.7] - (06/05/2022) 

### Bugs
- Fix default settings overriding BM settings

### Enhancements
- Add support for a refresh token
- Add a unique chat ID parameter

## [0.2.6] - (21/03/2022) 

### Enhancements
- add `ignore-storage` option

### Bugs
- Fix image upload crash

## [0.2.5] - (16/12/2021) 

### Enhancements
- Add user signup status callback

### Bugs
- Fix crash on back swipe

## [0.2.5-Beta] - (06/12/2021) 

### Enhancements
- Added backword compatablity

## [0.2.4] - (11/11/2021) - Nov

### Enhancements
- Add support for custom loader
- Fix push notification
- Add option to hide tab bar

### Bugs
- fix local storage sync issue
- fix launch message

## [0.2.3] - (26/10/2021) - Up Next

### Enhancements
- support for close action

### Bugs
- Fix logout and local cache

## [0.2.2-beta] - (28/09/2021) - Uses latest xcode 13 and min support for ios12.0

## [0.2.2] - (17/07/2021) - Lovre museum iOS

### Enhancements
- Fix launch message flow

## [0.2.1] - (10/07/2021) - Paradise Island iOS

### Enhancements
- pod support for iOS 11

## [0.2.0] - (02/07/2021) - Paradise Island iOS

### Features
- Add deeplink support
- Add clear chat support

### Enhancements
- Support for iOS 11

## [0.1.1] - (07/06/2021) - B+ iOS

### Enhancement
- Update dependency

## [0.1.0] - (12/04/2021) - New FY iOS

### Features
- Add Guest Signup
- Add Custom Signup
- Add External Events
- Add Custom CSS
- Add Bot customization 
- Add Support for push notification
