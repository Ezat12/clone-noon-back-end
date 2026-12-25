# clone-noon-back-end

An e-commerce REST API modelled on the catalogue and checkout flow of noon.com, built with Node.js, Express and MongoDB.

It covers the whole shopping path: browsing categories, subcategories, brands and products, searching and filtering, reviews and ratings, a wishlist, saved addresses, coupons, a cart, and orders paid either cash on delivery or by card through Stripe Checkout. Images are uploaded through the API and stored on Cloudinary.

This is a learning/practice project rather than a production service.

## Tech stack

| Area | Choice | Version (from `package.json`) |
| --- | --- | --- |
| Runtime | Node.js | not pinned (no `engines` field) |
| Framework | Express | ^4.19.2 |
| Database | MongoDB via Mongoose | mongoose ^8.4.4, mongodb ^6.7.0 |
| Auth | JSON Web Tokens | jsonwebtoken ^9.0.2 |
| Password hashing | bcryptjs | ^2.4.3 |
| Validation | express-validator | ^7.1.0 |
| File upload | multer (in-memory) | ^1.4.5-lts.1 |
| Image processing | sharp | ^0.33.4 |
| Image hosting | Cloudinary | ^2.4.0 |
| Payments | Stripe Checkout | ^16.5.0 |
| Email | nodemailer (SMTP) | ^6.9.14 |
| Misc | cors, compression, morgan, dotenv, slugify, uuid | cors ^2.8.5, compression ^1.7.4, morgan ^1.10.0, dotenv ^16.4.5, slugify ^1.6.6, uuid ^10.0.0 |
| Tooling | eslint (airbnb), prettier, nodemon | eslint ^8.57.0, prettier ^3.3.2, nodemon ^3.1.4 |

## Features

- **JWT authentication.** Signup and login return a signed token; `protectAuth` reads it from `Authorization: Bearer <token>`, loads the user, and rejects tokens issued before the last password change.
- **Roles.** Two roles are defined on the user model, `admin` and `user`, and route guards accept a list of roles per route.
- **Password reset by email.** A 6-digit code is generated, stored as a SHA-256 hash with a 10-minute expiry, mailed through SMTP, then verified before the new password is saved.
- **Catalogue CRUD.** Categories, subcategories, brands, products and category image galleries, each with slug generation, express-validator checks, and admin-only writes.
- **Nested resource routes.** Products can be listed per category, per subcategory and per brand; reviews per product; subcategories and image galleries per category.
- **Filtering, sorting, field selection, keyword search and pagination** on every list endpoint, through a shared `apiFeatures` helper (`?price[gte]=100&sort=-price&fields=title,price&keyword=phone&page=2&limit=20`).
- **Image pipeline.** Uploads are held in memory by multer, converted or resized with sharp, written to a temp file in `/tmp`, uploaded to Cloudinary, and the returned URL is stored on the document.
- **Reviews with rating aggregation.** Creating or deleting a review recomputes the product's `rating_average` and `ratingQuantity` with a Mongoose aggregation.
- **Wishlist and address book** stored as arrays on the user document.
- **Cart** per user, with quantity updates, item removal, clearing, a stored total, and a coupon step that writes a discounted total.
- **Orders.** Cash orders are created from a cart and decrement stock in a bulk write; card orders go through Stripe Checkout, with a webhook endpoint that creates the order when the session completes.
- **Sample data.** A small seeder that loads `utils/TestData/product.json` into the products collection.
- **Deployment config** for Vercel (`vercel.json`).

## Getting started

### Prerequisites

- Node.js 18 or newer, and npm.
- A MongoDB instance (local or Atlas).
- A Cloudinary account, for the image endpoints.
- An SMTP mailbox, for password reset emails.
- A Stripe account, only if you want to exercise card checkout.

### Install

```bash
git clone https://github.com/Ezat12/clone-noon-back-end.git
cd clone-noon-back-end
npm install
```

### Environment variables

Configuration is read by `dotenv` from a file named **`config.env`** in the project root (not `.env`). `config.env` is gitignored and no example file is committed, so create it yourself:

```ini
PORT=3000
NODE_ENV=development

# MongoDB connection string
DB_UIR=mongodb+srv://<user>:<password>@<cluster>/<db>

# JWT
SECRET_KET=replace-with-a-long-random-string
EXPRIES_TIME=90d

# Public base URL of this API, used to build profile image URLs
BASE_URL=http://localhost:3000

# Cloudinary
CLOUD_NAME=
API_KEY=
API_SECRET=

# SMTP for password reset mail
EMAIL_HOST=
EMAIL_PORT=465
EMAIL_USER=
EMAIL_PASS=

# Stripe
STRIPE_SECRET=
STRIPE_WEBHOOK_SECRET=
```

| Variable | Required | Read in | Notes |
| --- | --- | --- | --- |
| `DB_UIR` | yes | `config/connect-db.js` | The name is spelled `DB_UIR` in the code, not `DB_URI`. |
| `PORT` | no | `index.js` | Defaults to `3000`. |
| `NODE_ENV` | no | `index.js`, `middlewares/errorHandling.js` | Set to `development` to enable morgan request logging and stack traces in error responses. |
| `SECRET_KET` | yes | `server/auth-server.js` | JWT signing secret. The variable is spelled `SECRET_KET`. |
| `EXPRIES_TIME` | yes | `server/auth-server.js` | Token lifetime, e.g. `90d`. |
| `BASE_URL` | for profile images | `models/userModel.js` | Prefixed to the stored profile image filename. |
| `CLOUD_NAME`, `API_KEY`, `API_SECRET` | for image uploads | `utils/cloudinaryCofig.js` | Cloudinary credentials. |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS` | for password reset | `utils/sendEmail.js` | SMTP over TLS (`secure: true`). The `From` address is hard-coded in that file. |
| `STRIPE_SECRET` | for card checkout | `server/order-server.js` | |
| `STRIPE_WEBHOOK_SECRET` | for the webhook | `server/order-server.js` | |

### Run

There is no `start` script. Use one of these:

```bash
node index.js          # plain run
npm run start:dev      # nodemon, restarts on file changes
```

The API then listens on `http://localhost:3000` and every route lives under `/api/v1`. Requests are also served with `uploads/` mounted as static files at the root, which is where the user profile images are written.

### Seed sample products

The seeder reads `product.json` from the current working directory, so run it from its own folder:

```bash
cd utils/TestData
node seeder.js -i      # insert the products in product.json
node seeder.js -d      # delete every product
```

It loads `config.env` from the repo root, and exits with code `1` on success as well as on failure, so do not rely on its exit code in scripts.

## API reference

### Base URL, auth and roles

- Base path: `/api/v1`
- Protected routes expect a header: `Authorization: Bearer <token>`, where the token comes from `/api/v1/signup` or `/api/v1/login`.
- Access column below: **Public** means no token, **User** means any logged-in user, **Admin** / **Manager** mean the logged-in user's `role` must match.

### Response shapes

Single document:

```json
{ "data": { "_id": "...", "name": "..." } }
```

List endpoints return the page plus pagination metadata:

```json
{
  "result": 12,
  "paginationResult": { "currentPage": 1, "limit": 50, "numberOfPage": 1 },
  "data": [ ... ]
}
```

Login and signup return `{ "data": <user>, "token": "<jwt>" }`. Errors return `{ "status": <statusCode>, "message": "..." }`, and in `development` they also include the full error and stack. Note that the error handler currently replies with HTTP 400 for every error, including auth and not-found failures; the real status code is only in the body.

### Query features on list endpoints

List routes use a shared `apiFeatures` helper:

| Parameter | Effect |
| --- | --- |
| `?field=value` | Exact match on any model field, e.g. `?category=<id>` |
| `?price[gte]=100&price[lte]=500` | Range operators `gte`, `gt`, `lte`, `lt` |
| `?sort=-price,title` | Sort, `-` for descending. Defaults to `createdAt` |
| `?fields=title,price` | Select fields. Default excludes `__v`, `createdAt`, `updatedAt` |
| `?keyword=phone` | Case-insensitive regex search: `title`/`description` on products, `name` elsewhere |
| `?page=2&limit=20` | Pagination. Defaults to page 1, limit 50 |

### Auth

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| POST | `/api/v1/signup` | Public | `name`, `email`, `password`, `passwordConfirm`, optional `phone`. Returns the user and a token. |
| POST | `/api/v1/login` | Public | `email`, `password`. Returns the user and a token. |
| POST | `/api/v1/forgotPassword` | Public | `email`. Mails a 6-digit code, valid 10 minutes. |
| POST | `/api/v1/verifyRestCode` | Public | `restCode`. Marks the code verified. |
| POST | `/api/v1/restPassword` | Public | `email`, `newPassword`. Requires a verified code. Returns a fresh token. |

### Users

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/user/getDataUser` | User | The caller's own document. |
| PUT | `/api/v1/user/updateUserData` | User | Updates `name`, `slug`, `email`, `phone`, `birthday`, `gender`. |
| PUT | `/api/v1/user/updatePasswordUser` | User | `currentPassword`, `password`, `confirmPassword`. Stamps `passwordAt` and returns a new token. |
| DELETE | `/api/v1/user/deleteLoggerUser` | User | Soft delete: sets `active` to `false`. |
| PUT | `/api/v1/user/activeUser` | Public | `email`, `password`. Re-activates a deactivated account. |
| PUT | `/api/v1/user/change-password/:id` | User | Changes the password of the user in the URL. `multipart/form-data` not needed. |
| POST | `/api/v1/user` | Admin | Create a user. `multipart/form-data` with `profileImg`. |
| GET | `/api/v1/user` | Admin, Manager | List users. |
| GET | `/api/v1/user/:id` | Admin | One user. |
| PUT | `/api/v1/user/:id` | Admin | Update `name`, `slug`, `email`, `phone`, `role`, `profileImg`. |
| DELETE | `/api/v1/user/:id` | Admin | Hard delete. |

### Categories

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/categories` | Public | List, with query features. |
| POST | `/api/v1/categories` | Admin, Manager | `multipart/form-data`: `name`, `image`. Image is converted to JPEG and uploaded to Cloudinary. |
| GET | `/api/v1/categories/:id` | Public | One category. |
| PUT | `/api/v1/categories/:id` | Admin, Manager | Same fields as create; `image` optional. |
| DELETE | `/api/v1/categories/:id` | Admin | |

### Subcategories

Mounted twice: at `/api/v1/subcategories`, and nested as `/api/v1/categories/:categoryId/subcategory`.

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/subcategories` | Public | Nested form filters by the parent category. |
| GET | `/api/v1/subcategories/electronics` | Public | Returns 6 random subcategories plus 5 random products drawn from the `mobiles`, `laptops` and `video-games` categories, for the home page. |
| POST | `/api/v1/subcategories` | Admin, Manager | `multipart/form-data`: `name`, `image`, `category` (or take it from the nested `:categoryId`). |
| GET | `/api/v1/subcategories/:id` | Public | |
| PUT | `/api/v1/subcategories/:id` | Admin, Manager | `name`. |
| DELETE | `/api/v1/subcategories/:id` | Admin | |

### Brands

Mounted at `/api/v1/brands`, and nested as `/api/v1/brands/:brandId/product` for products.

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/brands` | Public | |
| POST | `/api/v1/brands` | Admin, Manager | `multipart/form-data`: `name`, `image`. |
| GET | `/api/v1/brands/:id` | Public | |
| PUT | `/api/v1/brands/:id` | Admin, Manager | |
| DELETE | `/api/v1/brands/:id` | Admin | |

### Products

Mounted at `/api/v1/product` (singular). Also reachable as `/api/v1/categories/:productCategoryId/product`, `/api/v1/subcategories/:productSubCategoryId/product` and `/api/v1/brands/:brandId/product`, where the list is filtered by that parent.

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/product` | Public | Query features, plus the keyword search on `title` and `description`. |
| POST | `/api/v1/product` | Admin, Manager | `multipart/form-data`: `title`, `description`, `quantity`, `price`, optional `price_discount`, `colors`, `category`, `subCategory`, `brand`, and the files `imgCover` (1) and `images` (up to 20). |
| GET | `/api/v1/product/:id` | Public | Populates the product's `reviews`. |
| PUT | `/api/v1/product/:id` | Admin, Manager | Same fields as create. |
| DELETE | `/api/v1/product/:id` | Admin | |

### Reviews

Mounted at `/api/v1/reviews`, and nested as `/api/v1/product/:productId/reviews`.

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/reviews` | Public | Nested form filters by product. |
| POST | `/api/v1/reviews` | User, Admin | `ratings` (1 to 5), `user`, `product`, optional `title`. One review per user per product; a plain user can only review as themselves. |
| GET | `/api/v1/reviews/:id` | Public | |
| PUT | `/api/v1/reviews/:id` | User | |
| DELETE | `/api/v1/reviews/:id` | User, Admin, Manager | Recomputes the product rating. |

### Wishlist

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/wishlist` | User | Populated product list. |
| POST | `/api/v1/wishlist` | User | Body `{ "product": "<productId>" }`. |
| DELETE | `/api/v1/wishlist` | User | Body `{ "product": "<productId>" }`. |
| DELETE | `/api/v1/wishlist/delete-all` | User, Admin | Empties the list. Declared with `router.use`, so it answers to any method on that path. |

### Addresses

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/addresses` | User | The caller's addresses. |
| POST | `/api/v1/addresses` | User | Body is the address object (`alias`, `details`, `phone`, `city`, `postCode`). Added with `$addToSet`. |
| DELETE | `/api/v1/addresses/:id` | User | Removes the address with that id. |

### Coupons

Every route here requires a logged-in `admin` or `manager`.

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/coupons` | Admin, Manager | |
| POST | `/api/v1/coupons` | Admin, Manager | `name`, `expire` (date), `discount` (percentage). |
| GET | `/api/v1/coupons/:id` | Admin, Manager | |
| PUT | `/api/v1/coupons/:id` | Admin, Manager | |
| DELETE | `/api/v1/coupons/:id` | Admin, Manager | |

### Cart

Every route here requires a logged-in `user` or `admin`.

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/cart` | User, Admin | The caller's cart, with products populated. |
| POST | `/api/v1/cart` | User, Admin | `{ "product": "<id>", "color": "black" }`. Price comes from `price_discount` when set, otherwise `price`; an existing line for the same product and colour gets its quantity incremented. Totals are recalculated on the server. |
| PUT | `/api/v1/cart` | User, Admin | `{ "discount": "<coupon name>" }`. Validates the coupon and expiry, then stores `totalCardPriceAfterDiscount`. |
| PUT | `/api/v1/cart/:cartItemId` | User, Admin | `{ "quantity": 3 }`. |
| DELETE | `/api/v1/cart/:cartItemId` | User, Admin | Removes one line. |
| DELETE | `/api/v1/cart` | User, Admin | Empties the cart. |

### Orders

Every route here requires a login. The webhook is separate and public (see below).

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| POST | `/api/v1/orders/:id` | User | Creates a **cash** order from the cart whose id is in the URL. Body `shippingAddress`. Decrements product stock, increments `sold`, and empties the cart. |
| GET | `/api/v1/orders` | User, Admin, Manager | A plain user sees only their own orders; admins and managers see all. |
| GET | `/api/v1/orders/getOrderUser` | User | The caller's orders. |
| GET | `/api/v1/orders/:id` | User, Admin, Manager | |
| GET | `/api/v1/orders/checkout-session/:cartId` | User | Creates a Stripe Checkout session in EGP for the cart total and returns the session object. |
| PUT | `/api/v1/orders/:id/paid` | Admin, Manager | Marks the order paid and stamps `paidAt`. |
| PUT | `/api/v1/orders/:id/delivered` | Admin, Manager | Marks the order delivered and stamps `deliveredAt`. |

### Stripe webhook

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| POST | `/webhook-checkout` | Public, Stripe signature | Mounted at the root, not under `/api/v1`, with a raw JSON body so the signature can be verified. On `checkout.session.completed` it creates the paid card order. |

### Category image galleries

Mounted at `/api/v1/imagesCategory`, and nested as `/api/v1/categories/:imageCategoryId/imagesCategory`.

| Method | Endpoint | Access | Notes |
| --- | --- | --- | --- |
| GET | `/api/v1/imagesCategory` | Public | Nested form filters by category. |
| POST | `/api/v1/imagesCategory` | Admin | `multipart/form-data`: `images` (up to 20 files) plus `category`. |
| GET | `/api/v1/imagesCategory/:id` | Public | |
| PUT | `/api/v1/imagesCategory/:id` | Admin | |
| DELETE | `/api/v1/imagesCategory/:id` | Admin | |

## Data models

All schemas use `{ timestamps: true }` unless noted.

**User** (`models/userModel.js`)
`name`, `slug`, `email` (unique, lowercased), `password` (bcrypt, cost 12, hashed in a `pre('save')` hook), `passwordAt`, `passwordRestCode`, `passwordRestExpires`, `passwordRestVerified`, `phone`, `birthday`, `gender` (`Male` | `Female`), `profileImg`, `role` (`admin` | `user`, default `user`), `wishlist` (refs to Product), `addresses` (subdocuments: `id`, `alias`, `details`, `phone`, `city`, `postCode`), `active` (default `true`).

**Category** (`models/categoryModel.js`)
`name` (unique, 3 to 30 chars), `slug`, `image`.

**SubCategory** (`models/subCategoryModel.js`)
`name` (unique, 2 to 30 chars), `slug`, `category` (ref Category, required), `image`.

**Brand** (`models/brandModel.js`)
`name` (unique, 2 to 30 chars), `slug`, `image`.

**Product** (`models/productMode.js`)
`title` (2 to 100), `slug`, `description` (min 5), `quantity`, `sold` (default 0), `price`, `price_discount`, `colors` (string array), `imgCover`, `images` (string array), `category` (ref Category), `subCategory` (array of refs), `brand` (ref Brand), `rating_average` (0 to 5, default 1), `ratingQuantity` (default 0), plus a virtual `reviews`. Reads populate `category`.

**Review** (`models/reviewModel.js`)
`title`, `ratings` (1 to 5), `user` (ref User), `product` (ref Product). Reads populate the reviewer's `name`. A static `getRatingAvg_RatingQun` recomputes the product's average and count, and runs after save and after removal.

**Cart** (`models/cartModel.js`)
`cartItem` (array of `product` ref, `color`, `quantity` default 1, `price`), `totalCardPrice`, `totalCardPriceAfterDiscount`, `user` (ref User). Reads and saves populate the products.

**Order** (`models/orderModel.js`)
`user`, `cartItem` (same shape as the cart line), `taxPrice` (default 0), `shippingAddress` (`alias`, `details`, `phone`, `city`), `shippingPrice` (default 0), `totalPriceOrder`, `paymentMethodType` (`card` | `cash`, default `cash`), `isPaid`, `paidAt`, `isDelivered`, `deliveredAt`. Reads populate the user's `name`/`email` and the product's `title`/`description`/`imgCover`.

**Coupon** (`models/couponModel.js`)
`name` (unique), `expire` (date), `discount` (percentage).

**ImagesCategory** (`models/imagesCategoryModel.js`)
`images` (string array), `category` (ref Category). No timestamps on this one.

## Project structure

```
clone-noon-back-end/
├── index.js                    # app setup: middleware, route mounting, error handler, listen
├── vercel.json                 # Vercel build config
├── .eslintrc.json              # airbnb + prettier lint rules
├── config/
│   └── connect-db.js           # mongoose connection
├── routes/                     # express routers, one per resource
│   ├── authRoutes.js           # signup, login, password reset
│   ├── userRoutes.js
│   ├── categoryRoutes.js
│   ├── subCategoryRoutes.js
│   ├── brandRoutes.js
│   ├── productRoutes.js
│   ├── reviewRoutes.js
│   ├── wishlistRoutes.js
│   ├── addressesRoutes.js
│   ├── couponRoutes.js
│   ├── cartRoutes.js
│   ├── orderRoutes.js
│   └── imagesCategoryRoutes.js
├── server/                     # controllers (handlers) for each router
│   ├── handlerFactory.js       # generic createOne / getAll / getOne / updateOne / deleteOne
│   ├── auth-server.js          # signup, login, JWT guards, password reset
│   ├── user-server.js
│   ├── category-server.js
│   ├── subCategory-server.js
│   ├── brand-server.js
│   ├── product-server.js
│   ├── review-server.js
│   ├── wishlist-server.js
│   ├── addresses-server.js
│   ├── coupon-server.js
│   ├── cart-server.js
│   ├── order-server.js         # orders, Stripe session, webhook
│   └── imagesCategory-server.js
├── models/                     # mongoose schemas
│   ├── userModel.js
│   ├── categoryModel.js
│   ├── subCategoryModel.js
│   ├── brandModel.js
│   ├── productMode.js
│   ├── reviewModel.js
│   ├── cartModel.js
│   ├── orderModel.js
│   ├── couponModel.js
│   └── imagesCategoryModel.js
├── middlewares/
│   ├── errorHandling.js        # central error handler
│   ├── uploadImage.js          # multer memory upload, single and mixed fields
│   └── validatorError.js       # express-validator result formatter
├── utils/
│   ├── apiError.js             # ApiError class
│   ├── apiFeatures.js          # filter, sort, fields, search, pagination
│   ├── cloudinaryCofig.js      # Cloudinary config and upload helper
│   ├── sendEmail.js            # nodemailer transport
│   ├── validator/              # express-validator chains per resource
│   └── TestData/               # product.json and seeder.js
└── uploads/                    # static files: brands, categories, imagesCategory, products, users
```

The naming convention is worth knowing before you read the code: `routes/*.js` holds the express routers, `server/*-server.js` holds the controllers, and the models are in `models/*Model.js`. `utils/` and `middlewares/` are shared helpers.

## Known limitations

- No automated tests.
- No API documentation beyond this file.

## Notes

- JavaScript, CommonJS, no build step.
- About 3,500 lines of JavaScript across 57 files.
