# Digital Fridge · Home food inventory

**English** · [Русский](README.ru.md) · *2026*

How much rice flour is left in the cupboard? Point your phone at the barcode and the app finds the item in your home inventory. You can check the remaining quantity, add a new batch with its own expiry date or see which recipes you have the ingredients for.

The screenshots show the mobile web app running against a local product database. Its original name, **Shefius**, is visible in the header.

## What’s in the cupboard?

Group stock by storage location or switch to photo tiles. The first screen shows the kitchen cupboard. The second shows a bag of Lenta rice flour, its photos, where it’s stored, the 97.5 g remaining and the batch expiry date.

<a href="stock-iphone.png"><img src="stock-iphone.png" width="275" alt="Kitchen cupboard in the Fridge tab. Each tile shows a product photo and its expiry date."></a>
<a href="product-iphone.png"><img src="product-iphone.png" width="275" alt="Lenta rice flour details, with a photo of the bag and 97.5 g in stock."></a>

## From a barcode to a new batch

1. **Scan the package.** The plus button in the Fridge tab opens the camera. The scanner is pointed at the barcode on the flour.
2. **Check the match.** The app shows “Already in stock,” the remaining quantity and the storage location. From here you can open the product or add a batch.
3. **Confirm the purchase details.** The form already has the flour and the kitchen cupboard selected. Enter the number of packs and the expiry date of the new batch.

<a href="barcode-iphone.png"><img src="barcode-iphone.png" width="224" alt="Rice flour barcode inside the scanner guides."></a>
<a href="recognized-iphone.png"><img src="recognized-iphone.png" width="224" alt="Scan result. The flour is already in the cupboard. The actions are Add batch and Open product."></a>
<a href="batch-iphone.png"><img src="batch-iphone.png" width="224" alt="New batch form with product photo, pack count, expiry date and storage location."></a>

I used Playwright to check this flow in a mobile browser. I fed a saved photo of the package into a simulated camera. The app used Apple Vision to decode the barcode, found the item in the local database and opened the new-batch form. The walkthrough ends before the batch is saved.

## What can I cook, and what should I buy?

The recipe catalogue checks stock against the ingredients for one serving. In this example, there’s enough for eggs with sausages and tomatoes, while the syrniki (cottage cheese pancakes) are missing three ingredients. In the Shopping tab you can build a basket from the weekly menu, dictate a list or compare prices.

<a href="recipes-iphone.png"><img src="recipes-iphone.png" width="275" alt="Recipe catalogue with dish photos and ingredient availability for each dish."></a>
<a href="shopping-iphone.png"><img src="shopping-iphone.png" width="275" alt="Shopping screen with the weekly basket, voice input and a shared household list."></a>

## How it works

The interface runs in the phone’s browser. Apple Vision decodes barcode images locally on a Mac. A Python server looks up the code in the Grocy catalogue, reads the associated batches and displays the confirmation form. Grocy stores quantities, units and expiry dates. Shefius calls Cenolov to compare store offers.

**Stack** · JavaScript, Python, Swift, Apple Vision, the Grocy REST API and SQLite.

[How Cenolov compares prices](../cenolov/README.md) · [← All projects](../../README.md)
