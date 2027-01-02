# TaxWidget troubleshooting

Help for both apps. Anything that applies to only one is labeled **iOS** or **Android**.

- [Installing and updating on iOS](#installing-and-updating-on-ios)
- [Installing and updating on Android](#installing-and-updating-on-android)
- [Scanning a receipt](#scanning-a-receipt)
- [The tax looks wrong](#the-tax-looks-wrong)
- [Widgets and reminders](#widgets-and-reminders)
- [Backups and moving to another phone](#backups-and-moving-to-another-phone)
- [Still stuck?](#still-stuck)

> **Before you delete the app, save a backup.** Open **Back up and restore** at the bottom of the home screen. Deleting TaxWidget deletes your receipts with it.

## Installing and updating on iOS

**The TestFlight link doesn't install anything.** Install Apple's free [TestFlight](https://apps.apple.com/app/testflight/id899247664) app first. Then open the [TaxWidget link](https://testflight.apple.com/join/JXJNwWAd) again on your iPhone.

**It says TaxWidget doesn't work on my iPhone.** You need iOS 17 or later. Check in **Settings > General > About**.

**It says the beta has expired.** Each test version works for 90 days. Open TestFlight and install the newest one.

**It only covers 17 cities, or I can't tag receipts.** You have build 1. Open TestFlight and update to the newest build.

**I don't see subtotals, tax lines such as Tax A and Tax B, or charges on bills.** You have build 2 or earlier. Open TestFlight and update to build 3 or later.

## Installing and updating on Android

The [install steps](README-Android.md#install-it) have pictures.

**Android warns me or blocks the install.** TaxWidget isn't in the Google Play Store, so Android asks you to allow the app you're installing from, such as your browser or Obtainium. To make sure a file is genuine, [check the download](README-Android.md#check-a-download).

**It says "App not installed."** Check that you have Android 9 or later and a 64-bit ARM phone. If you already have a copy of TaxWidget that came from somewhere else, such as one you built yourself, Android won't replace it with this one. Save a backup, delete that copy, then install again.

**I tapped Install in Obtainium and nothing happened.** If you just allowed Obtainium to install apps, go back and tap **Install** once more.

**Obtainium mentions a rate limit.** GitHub limits how often updates can be checked from one internet address, which you may share with other people. Switch between Wi-Fi and mobile data, or turn off your VPN, and try again. Otherwise, wait an hour, or download the [latest release](https://github.com/Fjlehner/TaxWidget/releases/latest) yourself and install it over the old version. Your receipts stay.

**Obtainium doesn't show an update.** Pull down on its list to check again. If the version still looks wrong, remove TaxWidget from Obtainium's list and [add it again](README-Android.md#with-obtainium-gets-updates). Leave **Uninstall from device** off, so your receipts stay.

**I don't see tax lines such as Tax A and Tax B, or an item type for alcohol.** Those came in version 0.1.4. Check for an update in Obtainium, or download the [latest release](https://github.com/Fjlehner/TaxWidget/releases/latest).

## Scanning a receipt

**"No text was found."** Lay the receipt flat in good light, fill the frame with it, and avoid shadows and glare. If it's faded, choose **Enter by hand**.

**Something was read wrong, or is missing.** You can fix everything before you save. Tap the store, city, date, items or tax to change it. Dates are easy to miss on online receipts. To fix a receipt you've already saved, open it and tap **Edit**.

**I can't save it.** Something the app needs is still missing. Check that there's a city, a date, at least one item with a price, and a sales tax amount. If no sales tax was charged, choose **No sales tax was charged** or enter 0.

**It's a gas receipt.** Gas and diesel are taxed by the gallon, so the app needs the number of gallons. Type it in if the scan missed it.

**The item type is wrong.** Tap the type to change it. The types use the Department of Revenue's names, and most everyday things are "Tangible personal property (general goods)."

**The total doesn't match the receipt.** Compare the items, sales tax and charges with the receipt, and fix whatever is different. A discount or a missed item is often the reason. The app adds them up for you on **iOS** (build 3 or later) and **Android** (version 0.1.3 or later).

**A charge on my phone bill, utility bill or registration is missing.** On the review screen, tap **Add another tax or charge** and enter it. If you don't see it, update the app: you need **iOS** build 3 or later, or **Android** 0.1.4 or later.

**The camera doesn't open.**
- **iOS:** open **Settings**, find TaxWidget, and turn on **Camera**.
- **Android:** TaxWidget uses your phone's own camera app, so make sure one is installed and turned on.
- **Either one:** use **Choose photo** or **Import file** instead.

**A PDF won't open.** If it's locked with a password, save a copy without one, or take a screenshot and use **Choose photo**.

## The tax looks wrong

**It's higher or lower than expected.** First check the city, date and item types, because a wrong one changes the answer. The city should be where you bought it or, for a delivery, where it was delivered. A city in the mailing address isn't always the city that taxes you. If everything is right, the store may have used the wrong rate.

**My receipt lists two sales taxes, such as Tax A and Tax B.** Some stores split the sales tax by rate, because groceries are often taxed less than other things. The letters are the store's own. In TaxWidget, **Sales tax** should be both added together. Beer, wine and spirits aren't taxed as groceries, so make sure their type isn't "Food for home consumption."

**It says the amount is an estimate.** The receipt doesn't show the sales tax, so the app worked it out from that day's rates. If you know the real amount, tap **Edit** and enter it.

**A tax I know about isn't listed.** Many receipts don't show every tax. Some, such as the state's cigarette and nicotine taxes, are already in the price. [Some local taxes aren't covered yet](README-iOS.md#all-of-colorado) either.

**It says "not confirmed."** No reliable source was found for that rate, rule or reason, and the app doesn't guess.

**It won't go back far enough.** Seventeen cities go back to 2008. For everywhere else, local rates start in 2022.

**My legislator isn't who I expected.** Check your House and Senate district numbers with the state's [Find My Legislator](https://leg.colorado.gov/find-my-legislator) page. District lines were also redrawn, so an older vote may show whoever held the seat then.

## Widgets and reminders

**The widget's total is out of date.** Open TaxWidget once to refresh it.

**I want the widget to show something else.** Touch and hold the widget, then:
- **iOS:** tap **Edit Widget**. If your changes don't stick, update to build 2 or later.
- **Android:** tap its settings button. On some phones, you may have to remove the widget and add it again.

**I'm not getting reminders.** They only come a week and a day before a tax change, so you may simply not be due one. Otherwise, make sure **Remind me before a change** is on in TaxWidget's list of coming tax changes, and that your phone allows notifications from TaxWidget.

## Backups and moving to another phone

**How do I move my receipts?** On the old phone, open **Back up and restore** and choose **Save a backup**. Get that file to the new phone, then choose **Restore a backup** there. It works between iPhone and Android, in either direction.

**Will restoring add everything twice?** No. Receipts you already have are skipped.

**It says the backup came from a newer version.** Update TaxWidget on this phone, then try again.

**I deleted the app without a backup.**
- **iOS:** your receipts may still be in a backup of your whole iPhone, if you make those.
- **Android:** TaxWidget's receipts aren't included in your phone's own backups, so they can't be recovered.

Backup files list your stores, dates and items and aren't locked with a password, so keep them somewhere private.

## Still stuck?

- **Either app:** fill out the [feedback form](https://docs.google.com/forms/d/e/1FAIpQLSc7H9sAro3C6HwTCr8e5tagX2u8ehcqfQTK7Il7Is0xuiSMGw/viewform). It goes to the developer, not the public, and you don't need an account.
- **Either app, in public:** [open an issue](https://github.com/Fjlehner/TaxWidget-privacy/issues). You need a free GitHub account, and **issues are public**.
- **iOS:** you can also open TestFlight, choose TaxWidget and tap **Send Beta Feedback**. That goes to the developer, not the public.

Please include:
- your phone model, and its iOS or Android version
- the TaxWidget version, which is at the bottom of the app's home screen (if it isn't there, look in TestFlight or Obtainium)
- what you did, what you expected and what happened
- the exact words of any message

**Don't send receipts or backup files.** If a screenshot helps, cover names, addresses, card numbers and anything else you wouldn't want public.

---

[TaxWidget for iOS](README-iOS.md) · [TaxWidget for Android](README-Android.md) · [iOS privacy policy](PRIVACY-iOS.md) · [Android privacy policy](PRIVACY-Android.md)
