## What platforms does the SDK support?
The Bad Elf GPS SDK is currently tested for support on iOS, Android, Windows Surface 2 & 3. Other platforms may be used, however Bad Elf does not provide support for other platforms at this time.

## I'm developing on iOS and iTunes Connect rejected my app during review because of an `Unsupported Accessory Bundle Identifier`, What gives?
Before your iOS app can be succuessfully submitted to Apple for review, you must have your iOS app whitelisted by Bad Elf. This process is free and can take around a week, so we strongly suggest planning ahead and NOT submitting your app to iTunes Connect until you have recieved whitelisting approval from us. Please see the [wiki regarding iOS App Whitelisting](https://github.com/BadElf/gps-sdk/wiki/iOS-Whitelisting-Guide) for more information.

## How long does iOS whitelisting take?
We have to submit your app's information to our Apple MFi team and that can take a few days to around a week for them to update everything, so plan accordingly with your release schedule.

## Do I need to be whitelisted for each iOS app update?
No. As long as the `Bundle Identifier` for your app does not change after whitelisting, your app will be approved to use Bad Elf GPS accessories.

## I need more control over the Bad Elf in my app, are there more API's to use?
We are constently testing and exposing various API's for developers to use with our products. Most require firmware updates on the Bad Elf so we release them in batches. You should `Watch` the GPS SDK repository for any updates.

## I want to use the Bad Elf logo in my app, can I do that?
Yes, but please [email us](mailto:sdk@bad-elf.com) first and get our permission so we know what's up and we'll send you the official logo to use.

## How do I get my app listed on your compatible apps page?
Just shoot us an email at [sdk@bad-elf.com](mailto:sdk@bad-elf.com) with your app's information and we'll do the hard work. We'll need to verify functionality with our products, so if you have a paid app, please provide us with a download code.

## I used your old iOS framework, can I still use it?
Sure, but just be aware that we no longer offer any support for our legacy iOS Framework. It will continue to work in your app just fine if you have been whitelisted, however no development will be done on this library in the future. We strongly suggest you migrate to the new GPS protocol.

## What's with the name "Bad Elf"?
Although choosing a company name can be quite challenging, apparently sufficient quantities of German beer and hearty cuisine greatly aid the brainstorming process. The Bad Elf name was conceived in October 2009 while attending a conference in Ludwigsburg, Germany. Curious about the hidden meaning behind the name Bad Elf? If you know basic German, and if you stare into the eyes of the Bad Elf, you will put one and one together.