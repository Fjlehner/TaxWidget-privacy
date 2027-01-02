# TaxWidget for iOS

**See where the sales tax and the other taxes and charges on your Colorado receipts go, what changed, and who approved them.**

TaxWidget is an iPhone/iPad app that reads a receipt and splits the tax between the state, county, city and special districts that got it. Then it shows how the rates have changed since 2008, which law or ballot measure changed them, and how your own state legislators voted.

Using Android? See [TaxWidget for Android](README-Android.md).

> **Beta:** [install TaxWidget for iOS with TestFlight](https://testflight.apple.com/join/JXJNwWAd), Apple's free app for trying out beta versions.

<p align="center"><img src="images/ios/1-overview.png" width="560" alt="TaxWidget's home screen: $101.63 in taxes on four sample receipts, personal and small business, split by who got it, with a Home Screen widget beside it"></p>

## What it does

### Breaks down every receipt

Scan a paper receipt, import a photo or PDF, or share one from another app. TaxWidget reads it, lets you fix anything it got wrong, and checks the tax you were charged against the rates on that date. Charges the state formally calls fees, such as the Retail Delivery Fee, are shown on their own. In its own wording, the app strikes out that word and adds another: ~~fee~~ tax.

### Shows why you're paying more

Compare a receipt with any year back to 2008: same items, same prices, different taxes. Each change comes with its start date, what brought it about, its alleged purpose and a source. Lost buying power from inflation is shown separately.

| Every receipt, broken down | Why am I paying more? |
|:---:|:---:|
| <img src="images/ios/2-receipt.png" width="400" alt="A sample Denver receipt with $82.57 in taxes, split between the state, the city and two districts"> | <img src="images/ios/3-history.png" width="400" alt="The same receipt compared with 2008: $12.86 more tax, with each change listed"> |

### Tells you who voted for it

Pick your state House and Senate districts, with no address needed. For the state laws it covers, TaxWidget shows how your senator and representative voted, whether they sponsored the bill, and which governor signed it. If yours wasn't in office yet, it shows who held the seat. For local taxes, it shows what voters decided and, where records were found, how the city council or county board voted.

| Did yours vote for it? | Who held the seat then? |
|:---:|:---:|
| <img src="images/ios/4-votes.png" width="400" alt="The law behind the Retail Delivery Fee, with one no vote and one yes vote highlighted in red"> | <img src="images/ios/9-who-voted.png" width="400" alt="The votes on the ammunition excise tax, including the representative who held the seat at the time"> |

### Warns you about what's next

See the tax changes coming in 2027 for your city and statewide, and what your own receipts would cost at the new rates. If a 2026 receipt has computer software on it, the app shows what the state's 2.9% sales tax would add from January 1, 2027. You can turn on a reminder before each change.

<p align="center"><img src="images/ios/6-changes.png" width="400" alt="Wheat Ridge's sales tax on $100 rising from $8.00 to $9.75 in January 2027 and $10.08 in July 2027"></p>

### Adds it all up

See your total by month or year, what each tax has cost you, and which months cost the most. A Home Screen widget keeps the total in view.

| What did each tax cost you? | How much did you pay in May? |
|:---:|:---:|
| <img src="images/ios/7-each-tax.png" width="400" alt="Each tax added since 2008 and what it cost across the sample receipts"> | <img src="images/ios/10-months.png" width="400" alt="A chart of the tax paid in each month of 2026, using sample receipts"> |

### Keeps personal and small business apart

Tag a receipt as personal or small business when you check it. Then see your totals, monthly chart, cost of each tax and thank-you images for one, the other or both. The Home Screen widget can do the same.

| Personal or small business? | What does it cost your business? |
|:---:|:---:|
| <img src="images/ios/11-tag.png" width="400" alt="The screen for checking a sample receipt, tagged as small business"> | <img src="images/ios/12-small-business.png" width="400" alt="The home screen showing only small business receipts, beside a thank-you image that says my small business"> |

### Lets you say thanks

Make a sarcastic thank-you image for the legislators who backed a tax, or the governor who signed it. Images never show the store, date or items on your receipts, and nothing is posted unless you share it.

| Send them your thanks | And list every gift |
|:---:|:---:|
| <img src="images/ios/8a-thank-you.png" width="400" alt="A sample thank-you image addressed to a senator and a representative"> | <img src="images/ios/8b-thank-you-laws.png" width="400" alt="The next image in the set, listing three laws and how each legislator voted or sponsored"> |

## Coming in build 3

These aren't in TestFlight yet:

- **More than sales tax:** the Specific Ownership Tax and registration ~~fees~~ taxes on vehicles, surcharges on phone bills (911, 988 and telephone disability access), the Energy Assistance System Benefit Charge on utility bills, ~~fees~~ taxes on rental cars and tires, the paint stewardship assessment, and charges on prepaid phone service. Each comes with its law, alleged purpose and votes where records exist.
- **Colorado's own names:** each tax or charge will be grouped by what the state calls it, such as Specific Ownership Tax, excise tax, fees, surcharges, charges or assessments.
- **Easier to check:** the review screen will show the subtotal before tax and the total with taxes, and say when they don't match the receipt.
- **Tax lines such as Tax A and Tax B:** some receipts split the sales tax by rate. TaxWidget will show what each line was charged on and who got it. In Fort Collins, for example, beer pays both lines and groceries pay only one.
- **Alcohol:** beer, wine and spirits will have their own item type. TaxWidget will also name the state's Liquor Tax, which is hidden in the price.
- **How they got the seat:** whether a legislator was appointed or elected, and how many votes they won by.
- **Better scanning:** tilted receipts, savings lines, and downloaded games and software.

| What are Tax A and Tax B? | Does it match your receipt? |
|:---:|:---:|
| <img src="images/ios/14-tax-lines.png" width="400" alt="A sample grocery receipt with Tax A charged on everything and Tax B only on alcohol, with who got each one"> | <img src="images/ios/15-does-it-match.png" width="400" alt="The screen for checking a sample receipt, with the subtotal before tax, two tax lines and the total with taxes"> |

| What's in your registration? | Elected or appointed? |
|:---:|:---:|
| <img src="images/ios/16-registration.png" width="400" alt="A sample vehicle registration with $407.13 in taxes and surcharges"> | <img src="images/ios/17-elected-or-appointed.png" width="400" alt="The law behind an electric vehicle charge, with how each legislator voted and how they won their seat"> |

## All of Colorado

TaxWidget covers every Colorado city and town, plus the unincorporated parts of each county, using the state's published rates. Pick a place to see each tax charged there and what it exempts, with the Department of Revenue's own exemption letters.

<p align="center"><img src="images/ios/13-all-of-colorado.png" width="400" alt="The five sales taxes charged in Vail, with each one's rate and exemption letters"></p>

Some places have more detail than others:

- **Back to 2008, with who approved each local increase:** Arvada, Aspen, Aurora, Boulder, Centennial, Colorado Springs, Denver, Fort Collins, Greeley, Lakewood, Longmont, Loveland, Pueblo, Thornton, Westminster, Wheat Ridge and Windsor.
- **Everywhere else:** local rates go back to 2022, and the reason for a local change usually says "not confirmed."
- **Cities that collect their own sales tax:** outside the list above, their exemptions and most of their 2027 rates aren't confirmed yet, and the app says so.
- **Not included:** lodging taxes, and outside the list above, special city taxes such as those on marijuana or restaurants, and some shopping center charges. The edges of a few fire districts aren't confirmed.

## Where the facts come from

Tax rates, laws, votes and election results come from public records, mainly the Colorado Department of Revenue, the Colorado General Assembly and the cities themselves, with some from news reports. The app links to its sources. When something couldn't be confirmed, it says so.

## Your privacy

Your receipts are read on your iPhone. There are no accounts, ads or tracking, and your receipts aren't sent to the developer. Read the [iOS privacy policy](PRIVACY-iOS.md).

## Good to know

- It needs an iPhone with iOS 17 or later. This page and its screenshots cover the iOS version only.
- It tracks the taxes on what you buy, for yourself or a small business. It doesn't track expenses or deductions, or file tax returns.
- Receipts don't always show every tax. Some, such as the state's cigarette and nicotine taxes, are built into the price. TaxWidget names those without guessing an amount.
- It's a beta, so expect mistakes. Check anything important against the official source.

Something not working? See [Troubleshooting](TROUBLESHOOTING.md).

Found a mistake or have an idea? Fill out the [feedback form](https://docs.google.com/forms/d/e/1FAIpQLSc7H9sAro3C6HwTCr8e5tagX2u8ehcqfQTK7Il7Is0xuiSMGw/viewform). It goes to the developer and doesn't need an account. You can also [open an issue](https://github.com/Fjlehner/TaxWidget-privacy/issues) on GitHub, but issues are public. Either way, please don't include receipts or personal information.

---

*TaxWidget is not a government app and isn't affiliated with the State of Colorado or any city or county. All screenshots use sample receipts, and the legislators shown are examples.*
