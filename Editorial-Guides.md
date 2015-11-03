# Creating content guides in DemandWare

Before creating decide on a column layout for the guide based on brief.You can see example modules and column layouts here: [Guide Template](http://staging.web.annsummers.demandware.net/s/AS-GB/guide-template-v1.html)

**ALL WORK SHOULD BE DONE IN DEV (not staging)**
This will help to avoid having to turn categories/content off daily if approval is slow

***

## 1. Add a Content Asset for this new guide
Naming convention should be created by adding a double underscore* in front of Epiphany's suggested URL for the page e.g. if the suggested url is:  
`URL: /mens-guide-to-buying-sexy-lingerie/`  
Then the Content Asset should be named:  
`__mens-guide-to-buying-sexy-lingerie`  

(*Underscores indicate to us that the Asset should not be viewable on the regular .html URL directly, but is shown via a Content Slot instead)

## 3. Creating your html
New guides might be easier to copy a base template from our [Guide Template](http://staging.web.annsummers.demandware.net/s/AS-GB/guide-template-v1.html) along with other available HTML styles for common elements like tables images etc which are deomnstrated in the [Editorial Guide](http://staging.web.annsummers.demandware.net/s/AS-GB/editorial-style-guide-v1.html)
**Do not code directly in DemandWare!** (Please.). Instead code the HTML and save it in `[Mac Server]/Current Work/Work/web-design/Jobs/JO00025 - EPIPHANY GUIDES/` and save using the name of the Content Asset   
e.g.
`__mens-guide-to-buying-sexy-lingerie.html`

## 4. Cleaning up guide content
Since MS Word inserts characters etc you will need to convert the content using something like: http://wordtohtml.net/ (it may generate some cruddy tags that you can remove yourself though)

## 5. Add a subcategory
To get the new guide to show in the mega nav you will need to create a subcategory under 'Help to Buy' for relevant parent category. Using the guide name for the category id e.g. `mens-guide-to-buying-sexy-lingerie` and naming the category accordingly.
##### Add the following set-up to the subcategory
 - Assign 4 x gift cards to the subcategory (or it won't show).
 - Set 'Online' and 'Show in Menu' both to true
 - Assign rendering template of `rendering/category/categorylanding`

## 6. Assign the Content Asset to the subcategorie's Content Slot
catlanding-banner-carousel should be assigned to the Content Asset (leave the rest empty!)

## 7. Redirect the Content Asset to the Subcategory URL
By default all Assets are viewable on a static URL e.g. /__mens-guide-to-buying-sexy-lingerie.html create a redirect rule to point this page back to the subcategory.

## 8. BOOM! (Go seek approval of the marketing gurus)