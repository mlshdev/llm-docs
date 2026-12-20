> Snapshot-pinned source payload for Apple Xcode and developer tools snapshot-18151e573321; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/xcode/customizing-your-distribution-method

# Customizing your distribution method

**Kind:** Article

Manage distribution settings yourself instead of choosing presets with common configurations.

<a id="Overview"></a>

## Overview

To modify specific distribution settings, use the custom distribution method.

In the Archives organizer, select the archive you want to distribute, and then click Distribute App. In the sheet that appears, select Custom and then click Distribute. In the next sheet, select the distribution method to customize and click Next.

![A screenshot of the “Select a method for distribution” sheet in the Archives organizer showing the App Store Connect method selected and the Next button below.](https://developer.apple.com/images/com.apple.Xcode/select-custom-distribution-method@2x.png)

In the following sheets, customize settings depending on the distribution method you select. For more information on the distribution methods, see [Distribution](distribution.md).

<a id="Select-a-destination-option"></a>

## Select a destination option

For the App Store Connect and Direct Distribution methods, select a destination option as well.

For App Store Connect, choose whether to upload your build to App Store Connect, or export and upload it later.

For Direct Distribution, choose whether to upload your macOS app to the Apple notary service, or export your app without notarizing it.

<a id="Choose-App-Store-and-TestFlight-options"></a>

## Choose App Store and TestFlight options

For App Store Connect or TestFlight Internal Only, choose from these App Store Connect distribution options:

- **Upload your app’s symbols**: Allows Apple to provide you with symbolicated crash logs and other diagnostic information. A symbolicated log replaces memory addresses in logs with human-readable function names and line numbers. The symbols can also be useful in compatibility testing of your app with Apple products and services.
- **Manage version and build number**: Allows Xcode to update the build number of all the content in your archive.
- **TestFlight internal testing only**: Prepares the app for distribution through TestFlight and restricts access to your team. Use this option to prevent a development build of your app from being submitted to the App Store.

<a id="Select-code-signing-options"></a>

## Select code signing options

If the distribution method involves code signing, select either “Automatically manage signing”, to let Xcode manage code signing for you, or “Manually manage signing”.

If you select “Manually manage signing”, create provisioning profiles yourself in your [developer account](https://developer.apple.com/programs/). For more information, see the Provisioning Profiles section of [Developer Account Help](https://developer.apple.com/help/account/).

To download provisioning profiles in Xcode, select your account in Xcode \> Settings \> Apple Accounts, select your team, and click the Download Manual Profiles button.

<a id="Enable-app-thinning-and-on-demand-resources"></a>

## Enable app thinning and on-demand resources

For distribution methods that don’t upload builds to App Store Connect, configure app thinning and on-demand resources settings. For more information about app thinning and on-demand resources, see [Reducing your app’s size](reducing-your-app-s-size.md) and [Doing advanced optimization to further reduce your app’s size](doing-advanced-optimization-to-further-reduce-your-app-s-size.md).

<a id="Export-or-upload-your-build"></a>

## Export or upload your build

For App Store Connect distribution, click Upload in the last sheet to distribute your app using TestFlight or the App Store. Otherwise, click Export in the last sheet to save the files on disk.

## See Also

### Distribution and release

- [Distributing your app for beta testing and releases](distributing-your-app-for-beta-testing-and-releases.md): Upload your archive using Xcode, share it with testers through TestFlight, and submit it to App Review.
- [Distributing apps to your development devices](distributing-apps-to-your-development-devices.md): Test apps on your own devices that you register in your developer account.
- [Locating device identifiers](locating-device-identifiers.md): Get the unique identifier for a device before registering it in your developer account.
- [Packaging Mac software for distribution](packaging-mac-software-for-distribution.md): Build a zip archive, disk image, or installer package for distributing your Mac software.
