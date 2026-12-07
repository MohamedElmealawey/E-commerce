# E-Commerce Store — MERN

A full-stack e-commerce application with a customer storefront and a separate seller dashboard. Customers browse products by category, manage a cart and saved addresses, and check out with cash on delivery or Stripe. Sellers log in separately to add products with images, update stock and see every order.

**Frontend:** React (Vite), React Router, Tailwind CSS, Axios, React Context
**Backend:** Node.js, Express, MongoDB (Mongoose), JWT, Multer, Cloudinary, Stripe

## Features

**Storefront**
- Browse all products and filter by category, with product detail pages
- Cart saved per user through the API (`POST /api/cart/update`)
- Address book: add and fetch saved delivery addresses
- Checkout with cash on delivery or Stripe Checkout
- Order history for the signed-in user
- Register, login and logout with a JWT kept in a `token` cookie

**Seller dashboard**
- Separate seller login, checked against `SELLER_EMAIL`
- Add products with multiple images uploaded through Multer to Cloudinary
- Product list and stock updates
- All customer orders

**Server**
- Six route groups: `/api/user`, `/api/seller`, `/api/product`, `/api/cart`, `/api/address`, `/api/order`
- `authUser` and `authSeller` middleware verify the `token` and `sellerToken` cookies
- Stripe webhook at `POST /stripe`, read as a raw body, for payment confirmation

## Live demo

No storefront is deployed yet. The API itself runs on Vercel at https://server-five-chi-33.vercel.app and answers `Api is working`. That is the server only, not a UI.

## Run locally

**Server**

```bash
cd server
npm install
cp .env.example .env     # then fill in the values below
npm start                # nodemon server.js
```

The server listens on `PORT` (the example file uses 4000; the code falls back to 4001). CORS is fixed to `http://localhost:5173`, so run the client on that port or change the origin in `server/server.js`.

`server/.env`

```
PORT=4000
DB_URL=              # MongoDB connection string
TOKEN_PASS=          # JWT signing secret
NODE_ENV=development
CLOUDINARY_NAME=
API_KEY=
API_SECRET=
SELLER_EMAIL=        # the one account allowed into the seller dashboard
SELLER_PASS=
STRIPE_PUBLISH_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
```

**Client**

```bash
cd client
npm install
cp .env.example .env
npm run dev              # http://localhost:5173
```

`client/.env`

```
VITE_BACKEND_URL=http://localhost:4000
VITE_CURRENCY=$
```

## Project structure

```
E-commerce/
├── client/                    # React storefront + seller dashboard (Vite)
│   ├── src/
│   │   ├── components/        # NavBar, ProductCard, Categories, MainBanner, seller/
│   │   ├── context/           # AppContext.jsx — auth, cart and product state
│   │   ├── pages/             # Home, AllProducts, ProductCategory, ProductDetails,
│   │   │                      # Cart, AddAddress, MyOrders, seller/
│   │   └── assets/
│   └── .env.example
└── server/
    ├── config/connectDB.js
    ├── controllers/           # user, seller, product, cart, order, address
    ├── middleware/            # authUser.js, authSeller.js
    ├── models/                # userSchema, productSchema, orderSchema, addressSchema
    ├── routes/                # one router per resource
    ├── utils/                 # cloudinary.js, multer.js
    └── server.js
```

## Notes

- Product images are stored on Cloudinary; only the URL is saved in MongoDB.
- The seller account is a single account configured through environment variables, not a full roles system.
