# Shibani's Crochet Corner

## Run it
    npm install
    npm run dev        (opens at http://localhost:5173)
    npm run build      (website files go to the "dist" folder)

## Update products
Open `src/data/products.js`. Copy one product block, change the name, price (a number like 100, or null for "Contact for Price") and the photo path, and save. Put photos in `public/images/...`.
Other settings (WhatsApp number, Instagram link): `src/utils/whatsapp.js`. Categories: `src/data/categories.js`.
