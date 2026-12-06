# practicedemo
Preview link - https://practice-demo-7ihkuxfm.myshopify.com/products/woodland-green-tiles
# Task 1 – Custom-size worktop
First Customer enters length/width (mm), with min/max validation and size saved as line item properties in cart,checkout.
Pricing -  Shopify charges variant price × quantity, so 1 quantity = 0.01 m².
Cheating - a user can edit the page or change the quantity in the cart.
Protection - a Liquid check in the cart (server side) compares size and quantity.
If they don't match, it shows an error and disables Checkout and going directly to /checkout is still possible.
Screenshots - https://prnt.sc/hvIHS2Z-h5V_  https://prnt.sc/yLHldhJSMeur - https://prnt.sc/B-_6urWttjqS

# Task 2 – Collection filtering
- Colour and Finish linked by product metafields.
- Filters: colour (swatches), finish, thickness, using Search & Discovery + Dawn AJAX filtering
- SEO: canonical points to the clean collection URL. Filtered/sorted URLs get
  `noindex, follow`.
  screenshot - https://prnt.sc/EQhWtrN6bU6M

# Task 3 – Performance and SEO (mobile, Lighthouse)
Homepage, mobile, Lighthouse 13.5.0.

Full reports (download and open in a browser):
- [Before](docs/lighthouse/lighthouse-before.html)
- [After](docs/lighthouse/lighthouse-after.html)

# Task 4 – Front-end fixes
  FAQ: div → `<button>` with `aria-expanded` / `aria-controls`, keyboard works, focus style. Issue - https://prnt.sc/FuzVVBAUBd6G Fix - https://prnt.sc/0j4pg2qGKzbR
- Images: `image_tag` with width/height, srcset, sizes, lazy loading.  
- Mega menu: overlapped at 990–1199 px with many items → drawer below 1200 px. Issue - https://prnt.sc/5-UBwkNGHUWE Fix - https://prnt.sc/qZt7FUC1v3zd
  Dawn's `<details>` menu already supports keyboard, Escape and touch.
  
# Task 5 
1)Metaobjects, metafields and tags
1.Tags
Tags are sued as simple labels on a product. We can filter products by tag and create automated collections based on tags.
2. Metafield - extra information or specifications for one product
3. Metaobject its structured data with several fields, used as repeated blocks with
  different values.

2)Migrating to a new theme
I dont have experience in migration what i do like first backup old theme and test new theme in unpublished draft and check all the template working fine or not and click and check all the url.

3)Checkout price differs from the product page
I haven't faced and fixed this issue yet, but I would first check if it is a JavaScript or cache
problem.

4)Bulk import of 200+ products, safe to re-run
first i check the product with handle as the unique key or not using ai tool and i will use Matrixify app or Test with 5 products on the dev store first and then do remaining all 
