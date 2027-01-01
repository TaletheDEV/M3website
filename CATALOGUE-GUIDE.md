# Updating the M3 product catalogue

The public website reads product listings from `products.json`. Only people
with write access to the GitHub repository can change the catalogue or upload
photos. Changes are published to the public site after GitHub Pages finishes
building.

## Edit a product

1. Sign in to GitHub and open the
   [M3website repository](https://github.com/TaletheDEV/M3website).
2. Open `products.json` and choose **Edit this file**.
3. Update a product's details, or copy a product object to add another item.
4. Choose **Commit changes** to save. Keep valid JSON syntax: double quotes,
   commas between fields, and no comma after the final field.

Each product uses these fields:

```json
{
   "name": "Crocs",
  "category": "Category name",
  "description": "Short product description",
  "badge": "Optional short label",
  "price": "K45",
  "tone": "#e6ded2",
   "emoji": "🛍️",
   "image": "images/products/product-photo.jpg",
  "images": [
     "images/products/product-photo.jpg",
     "images/products/another-photo.jpg"
  ],
  "quantityUnit": "pairs",
   "variants": [
     { "size": "9", "color": "Black", "quantity": 5 }
   ],
   "optionsPrompt": "Ask us about available sizes and colors."
}
```

`name`, `category`, and `description` are required. `badge`, `price`, `tone`,
`emoji`, `image`, `images`, `quantityUnit`, `variants`, and `optionsPrompt` are
optional. Set `quantityUnit` to describe the unit counted in each variant's
`quantity`, such as `"pairs"` for Crocs. If no image is supplied, the emoji is
shown. The category filters on the site are created automatically from the
catalogue. When `images` is supplied, the product card offers a photo gallery
with thumbnails and previous/next controls.

## Set available sizes, colors, and quantities

For Crocs and slides, add one `variants` entry for each size/color combination.
Set `quantityUnit` to `"pairs"` so the product card shows the count clearly,
for example `Black / Size 9 · QTY: 5 pairs available`:

```json
"quantityUnit": "pairs",
"variants": [
   { "size": "9", "color": "Black", "quantity": 5 },
   { "size": "8", "color": "White", "quantity": 1 }
]
```

For scents for him and her, put the fragrance name or type and size in `type`,
then enter its available quantity:

```json
"variants": [
   { "type": "Fresh scent, 50ml", "quantity": 3 },
   { "type": "Woody scent, 100ml", "quantity": 1 }
]
```

Leave `variants` empty and add an `optionsPrompt` when current options or stock
have not been entered. The site will show the prompt so customers can contact
M3 to confirm availability.

## Add or replace a product photo

1. In the repository, choose **Add file → Upload files**.
2. Upload the photo to `images/products/` (create the folders if needed).
   Use a short filename with no spaces, such as `black-crocs.jpg`.
3. Commit the photo to the `main` branch.
4. Edit that product in `products.json` and set its `image` value to the exact
   path, for example `"images/products/black-crocs.jpg"`. For a photo gallery,
   add all image paths to an `images` array and keep `image` set to the photo
   used on the product card.
5. Commit the JSON change. The image path and filename are case-sensitive.

The repository and GitHub Pages site are public, so product details and photos
committed here will be visible to everyone. Repository write access controls
who can change them; never put passwords, private customer information, or
secret credentials in the repository.
