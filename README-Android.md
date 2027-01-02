# TaxWidget for Android

**See where the taxes, surcharges and other charges on your Colorado receipts and bills go, and who approved them.**

TaxWidget reads a receipt and splits the sales tax between the state, county, city and special districts that got it. It also shows the excise taxes, ~~fees~~ taxes, surcharges and other charges added on top, and the ones already inside the price of gas.

Using an iPhone? See [TaxWidget for iOS](README-iOS.md).

> **Beta:** [install TaxWidget for Android with Obtainium](#with-obtainium-gets-updates).

<p align="center"><img src="images/android/1-overview.png" width="560" alt="TaxWidget's Android home screen: a tax change coming to Wheat Ridge and $123.54 in taxes on six sample receipts, personal and small business, with a home screen widget beside it"></p>

## What it does

### Breaks down every receipt

Take a picture of a receipt, choose a photo or PDF, share one from another app, or type it in. TaxWidget checks the tax you were charged against the rates on that date. Charges the state formally calls fees, such as the Retail Delivery Fee, are shown on their own. In its own wording, the app strikes out that word and adds another: ~~fee~~ tax.

The app adds up the items, tax and charges, and says when they don't match the total on the receipt. You can fix anything it got wrong before saving.

| Every receipt, broken down | Personal or small business? |
|:---:|:---:|
| <img src="images/android/2-receipt.png" width="400" alt="A sample Denver receipt with $82.57 in taxes, split between the state, the city and two districts"> | <img src="images/android/4-check.png" width="400" alt="The screen for checking a sample receipt: store, city, date, the small business tag, items, subtotal, tax and charges"> |

### Finds the taxes inside your gas price

Gas and diesel are taxed by the gallon, and most receipts don't list it. TaxWidget works out the state and federal excise taxes, ~~fees~~ taxes and surcharges from the gallons you bought.

<p align="center"><img src="images/android/3-fuel.png" width="400" alt="A sample gas receipt with $6.04 in taxes inside a $44.99 purchase"></p>

### Covers bills, rentals and registrations

TaxWidget covers more than sales tax. It also looks for the Specific Ownership Tax and registration ~~fees~~ taxes on vehicles, surcharges on phone bills (911, 988 and telephone disability access), the Energy Assistance System Benefit Charge on utility bills, ~~fees~~ taxes on rental cars and tires, the paint stewardship assessment, and charges on prepaid phone service. Each one comes with its law, alleged purpose and votes where records exist. If a scan misses one, tap **Add a state charge**. These have only been tested with made-up bills, so check yours line by line.

### Shows why you're paying more

Compare a receipt with any earlier year back to 2008: same items, same prices, different taxes. Each change comes with its start date, what brought it about, its alleged purpose and a source. Lost buying power from inflation is shown separately.

<p align="center"><img src="images/android/7-history.png" width="400" alt="The sample Denver receipt compared with 2008: $12.86 more tax, with each change listed"></p>

### Tells you who voted for it

Pick your state House and Senate districts, with no address needed. For the state laws it covers, TaxWidget shows how your senator and representative voted, whether they sponsored the bill, and which governor signed it. It also says whether they were appointed or elected, and how many votes they won by. If yours wasn't in office yet, it shows who held the seat. For local taxes, it shows what voters decided and, where records were found, how the city council or county board voted.

| Did yours vote for it? | Who held the seat then? |
|:---:|:---:|
| <img src="images/android/5-votes.png" width="400" alt="The law behind the Retail Delivery Fee, with one no vote and one yes vote highlighted in red"> | <img src="images/android/6-who-voted.png" width="400" alt="The votes on the ammunition excise tax, including the representative who held the seat at the time"> |

<p align="center"><img src="images/android/17-elected-or-appointed.png" width="400" alt="The law behind an electric vehicle charge, with how each legislator voted and how they won their seat"></p>

### Warns you about what's next

See the tax changes coming in 2027 for your city and statewide, and what your own receipts would cost at the new rates. If a 2026 receipt has computer software on it, the app shows what the state's 2.9% sales tax would add from January 1, 2027. You can turn on reminders a week and a day before each change.

<p align="center"><img src="images/android/8-changes.png" width="400" alt="Wheat Ridge's sales tax on $100 rising from $8.00 to $9.75 in January 2027 and $10.08 in July 2027"></p>

### Adds it all up

See your total by month or year, what each tax has cost you, and which months cost the most. A home screen widget keeps your total for this month, this year or all time in view.

| What did each tax cost you? | How much did you pay in May? |
|:---:|:---:|
| <img src="images/android/9-each-tax.png" width="400" alt="Each tax added since 2008 and what it cost across the sample receipts, with an image made for sharing"> | <img src="images/android/10-months.png" width="400" alt="A chart of the tax paid in each month of 2026, using sample receipts"> |

### Keeps personal and small business apart

Tag a receipt as personal or small business when you check it. Then see your totals, monthly chart, cost of each tax and thank-you images for one, the other or both. The home screen widget can do the same.

<p align="center"><img src="images/android/12-small-business.png" width="400" alt="The home screen showing only small business receipts, beside a thank-you image that says my small business"></p>

### Lets you say thanks

Make a sarcastic thank-you image for the legislators who backed a tax, or the governor who signed it. Images never show the store, date or items on your receipts, and nothing is posted unless you share it.

| Send them your thanks | And list every gift |
|:---:|:---:|
| <img src="images/android/11a-thank-you.png" width="400" alt="A sample thank-you image addressed to a senator and a representative"> | <img src="images/android/11b-thank-you-laws.png" width="400" alt="The next image in the set, listing three laws and how each legislator voted or sponsored"> |

### Backs up your receipts

Save a backup file wherever you choose and restore it on another phone. The same file works with the iPhone version.

## Coming in the next version

These aren't in version 0.1.3:

- **Colorado's own names:** each tax or charge will be grouped by what the state calls it, such as Specific Ownership Tax, excise tax, fees, surcharges, charges or assessments.
- **Tax lines such as Tax A and Tax B:** some receipts split the sales tax by rate. TaxWidget will show what each line was charged on and who got it. In Fort Collins, for example, beer pays both lines and groceries pay only one.
- **Alcohol:** beer, wine and spirits will have their own item type. TaxWidget will also name the state's Liquor Tax, which is hidden in the price.

| What are Tax A and Tax B? | Does it match your receipt? |
|:---:|:---:|
| <img src="images/android/14-tax-lines.png" width="400" alt="A sample grocery receipt with Tax A charged on everything and Tax B only on alcohol, with who got each one"> | <img src="images/android/15-does-it-match.png" width="400" alt="The screen for checking a sample receipt, with the subtotal before tax, two tax lines and the total with taxes"> |

<p align="center"><img src="images/android/16-registration.png" width="400" alt="A sample vehicle registration with $407.13 in taxes and surcharges"></p>

## What's different from the iPhone

- On newer iPhones, Apple's on-device AI helps sort items into types. Android doesn't have that, so check the item types yourself.
- Scanning uses your phone's own camera app instead of a document scanner.

## All of Colorado

TaxWidget covers every Colorado city and town, plus the unincorporated parts of each county, using the state's published rates. Pick a place to see each tax charged there and what it exempts, with the Department of Revenue's own exemption letters.

<p align="center"><img src="images/android/13-all-of-colorado.png" width="400" alt="The five sales taxes charged in Vail, with each one's rate and exemption letters"></p>

Some places have more detail than others:

- **Back to 2008, with who approved each local increase:** Arvada, Aspen, Aurora, Boulder, Centennial, Colorado Springs, Denver, Fort Collins, Greeley, Lakewood, Longmont, Loveland, Pueblo, Thornton, Westminster, Wheat Ridge and Windsor.
- **Everywhere else:** local rates go back to 2022, and the reason for a local change usually says "not confirmed."
- **Cities that collect their own sales tax:** outside the list above, their exemptions and most of their 2027 rates aren't confirmed yet, and the app says so.
- **Not included:** lodging taxes, and outside the list above, special city taxes such as those on marijuana or restaurants, and some shopping center charges. The edges of a few fire districts aren't confirmed.

## Install it

TaxWidget isn't in the Google Play Store. You need Android 9 or later on a 64-bit ARM phone, which covers most recent ones. It doesn't need Google Play services.

There are two ways to install it. Obtainium takes a few more steps the first time, but it can tell you when a new version is out.

### With Obtainium (gets updates)

[Obtainium](https://github.com/ImranR98/Obtainium) is a free app that installs and updates apps from the pages where they're released. It's made by someone else, not by TaxWidget.

**First, get Obtainium.** On your phone, open [Obtainium's latest release](https://github.com/ImranR98/Obtainium/releases/latest). Under **Assets**, download `app-arm64-v8a-release.apk`, then open it to install. Android may ask you to allow installs from your browser or files app. If Obtainium shows a welcome message or a note when it opens, read it and tap **Okay**.

**Then copy this address:**

```text
https://github.com/Fjlehner/TaxWidget
```

**And follow these steps:**

1. Open Obtainium and tap **Add**.

   <img src="images/android/install/1-tap-add.png" width="480" alt="Step 1: Obtainium's first screen, with the Add button at the bottom right circled">

2. Paste the address into **App source URL**, then tap **+**. Leave the settings below it alone.

   <img src="images/android/install/2-paste-the-address.png" width="480" alt="Step 2: the Add app screen, with TaxWidget's address pasted in the App source URL box and the plus button beside it. Leave the settings below it alone.">

3. Obtainium finds TaxWidget. Tap **Install**.

   <img src="images/android/install/3-tap-install.png" width="480" alt="Step 3: Obtainium has found TaxWidget and its latest version, with the Install button at the bottom right circled">

4. The first time, Android asks for permission. Turn on **Allow from this source**, then go back.

   <img src="images/android/install/4-allow-obtainium.png" width="480" alt="Step 4: Android's Install unknown apps screen, with the switch that lets Obtainium install apps circled. Android asks this once.">

5. Android asks if you want to install TaxWidget. Tap **Install**. If it doesn't ask, tap **Install** in Obtainium once more.

   <img src="images/android/install/5-confirm.png" width="480" alt="Step 5: Android asks whether you want to install TaxWidget, with Install circled. If it doesn't appear, tap Install in Obtainium once more.">

6. That's it. Tap TaxWidget's icon in the list to open it.

   <img src="images/android/install/6-done.png" width="480" alt="Step 6: TaxWidget in Obtainium's list of apps. Tap its icon to open it.">

**To update later,** open Obtainium and pull down on the list to check for new versions. If there's one for TaxWidget, tap TaxWidget, then **Update**. Your receipts stay on your phone.

Already installed TaxWidget yourself? Follow the same steps. Obtainium will recognize the version you have.

### Without Obtainium

1. On your phone, open TaxWidget's [latest release](https://github.com/Fjlehner/TaxWidget/releases/latest) and download the file ending in `.apk`.
2. Open it. Android may ask you to allow installs from your browser or files app.

To update, download the new version and install it over the old one, which keeps your receipts.

### Check a download

To check a file you downloaded, compare it with the SHA-256 on its release page. Every version is signed with the certificate that has this SHA-256 fingerprint:

```text
41:AC:43:76:7C:E0:8F:78:52:EC:0A:70:A0:E3:AB:4B:F6:CF:84:12:97:CF:FC:44:6B:F3:E6:4B:C8:5B:A2:45
```

## Where the facts come from

Tax rates, laws, votes and election results come from public records, mainly the Colorado Department of Revenue, the Colorado General Assembly and the cities themselves, with some from news reports. The app links to its sources. When something couldn't be confirmed, it says so.

## Your privacy

Your receipts are read on your phone. There are no accounts, ads or tracking, and the app has no internet permission, so it can't send your receipts anywhere. Read the [Android privacy policy](PRIVACY-Android.md).

## Good to know

- It tracks the taxes on what you buy, for yourself or a small business. It doesn't track expenses or deductions, or file tax returns.
- Receipts don't always show every tax. Some, such as the state's cigarette and nicotine taxes, are built into the price. TaxWidget names those without guessing an amount.
- It's a beta, so expect mistakes. Check anything important against the official source.
- The [code](https://github.com/Fjlehner/TaxWidget) is open source.

Something not working? See [Troubleshooting](TROUBLESHOOTING.md).

Found a mistake or have an idea? Fill out the [feedback form](https://docs.google.com/forms/d/e/1FAIpQLSc7H9sAro3C6HwTCr8e5tagX2u8ehcqfQTK7Il7Is0xuiSMGw/viewform). It goes to the developer and doesn't need an account. You can also [open an issue](https://github.com/Fjlehner/TaxWidget-privacy/issues) on GitHub, but issues are public. Either way, please don't include receipts or personal information.

---

*TaxWidget is not a government app and isn't affiliated with the State of Colorado or any city or county. All screenshots use sample receipts.*
