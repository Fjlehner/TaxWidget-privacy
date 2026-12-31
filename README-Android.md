# TaxWidget for Android

**See where the taxes on your Colorado receipts go, and who approved them.**

TaxWidget reads a receipt and splits the sales tax between the state, county, city and special districts that got it. It also shows the state charges added on top, and the ones already inside the price of gas.

Using an iPhone? See [TaxWidget for iOS](README-iOS.md).

> **Early test version:** there's no download yet. When there is one, it will be linked here.

<p align="center"><img src="images/android/1-overview.png" width="560" alt="TaxWidget's Android home screen: $105.75 in taxes on four sample receipts, split by who got it"></p>

## What it does

### Breaks down every receipt

Take a picture of a receipt, choose a photo or PDF, or type it in. TaxWidget checks the tax you were charged against the rates on that date. Charges the state formally calls fees, such as the Retail Delivery Fee, are shown on their own. In its own wording, the app strikes out that word and adds another: ~~fee~~ tax.

You can fix anything it got wrong before saving.

| Every receipt, broken down | Fix anything it misread |
|:---:|:---:|
| <img src="images/android/2-receipt.png" width="400" alt="A sample Denver receipt with $82.57 in taxes, split between the state, the city and two districts"> | <img src="images/android/4-check.png" width="400" alt="The screen for checking a sample gas receipt: store, city, date, gallons, tax and total"> |

### Finds the taxes inside your gas price

Gas and diesel are taxed by the gallon, and most receipts don't list it. TaxWidget works out the state and federal charges from the gallons you bought.

<p align="center"><img src="images/android/3-fuel.png" width="400" alt="A sample gas receipt with $6.04 in taxes inside a $44.99 purchase"></p>

### Shows who approved it

For the state charges it covers, TaxWidget shows when each one started, what brought it about, its alleged purpose and a source. Where the records were found, it also shows the House and Senate totals, the voters' decision and the governor who signed it.

<p align="center"><img src="images/android/5-law.png" width="400" alt="The law behind the Firearms and Ammunition Excise Tax, with the House, Senate and voter results"></p>

Pick your state House and Senate districts, and it also shows how your own legislators voted, and who held the seat before them.

### And more

- **What changed:** compare a receipt with any earlier year back to 2008, with what inflation did to $100.
- **Coming tax changes** for your city, with reminders a week and a day before if you want them.
- **Totals by month and year,** and what each tax has cost you.
- **Thank-you images** for the politicians who backed these laws, ready to share.
- **A home screen widget** with your total for this month, this year or all time.
- **Receipts shared from other apps,** and backups that also work with the iPhone version.

## What's different from the iPhone

- On newer iPhones, Apple's on-device AI helps sort items into types. Android doesn't have that, so check the item types yourself.
- Scanning uses your phone's own camera app instead of a document scanner.

## Cities covered so far

Arvada, Aspen, Aurora, Boulder, Centennial, Colorado Springs, Denver, Fort Collins, Greeley, Lakewood, Longmont, Loveland, Pueblo, Thornton, Westminster, Wheat Ridge and Windsor.

## Where the facts come from

Tax rates, laws, votes and election results come from public records, mainly the Colorado Department of Revenue, the Colorado General Assembly and the cities themselves, with some from news reports. The app links to its sources. When something couldn't be confirmed, it says so.

## Your privacy

Your receipts are read on your phone. There are no accounts, ads or tracking, and the app has no internet permission, so it can't send your receipts anywhere. Read the [Android privacy policy](PRIVACY-Android.md).

## Good to know

- It needs Android 9 or later on a 64-bit ARM phone, which covers most recent ones. It doesn't need Google Play services.
- It tracks taxes on what you buy. It isn't for business expenses or filing tax returns.
- Receipts don't always show every tax. Some, such as the state's cigarette and nicotine taxes, are built into the price. TaxWidget names those without guessing an amount.
- It's an early version, so expect mistakes. Check anything important against the official source.
- The [code](https://github.com/Fjlehner/TaxWidget) is open source.

Found a mistake, or want your city added? [Open an issue](https://github.com/Fjlehner/TaxWidget-privacy/issues). Issues are public, so please don't include receipts or personal information.

---

*TaxWidget is not a government app and isn't affiliated with the State of Colorado or any city or county. All screenshots use sample receipts.*
