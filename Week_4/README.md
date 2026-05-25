# Assignment 4: Backend Applications

This directory contains a complete, robust e-commerce backend built with Node.js, Express, and MongoDB. It implements schemas, middleware, and passwords encryption.

---

## Detailed Project Architecture & Schemas

The application is structured inside `/Simple-E-Commerce-app-Backend` using MVC separation:

### 1. Mongoose Models (`Models/`)

*   #### Product Model (`productModel.js`)
    Defines the structural schema for database products:
    *   **Fields**:
        *   `productName`: `String`, `required: [true, "Product name is required"]`.
        *   `price`: `Number`, `required: [true, "Product price is required"]`.
        *   `brand`: `String`, `required: [true, "Product brand is required"]`.
    *   **Schema Options**:
        *   `strict: true` (Prevents saving fields not defined in schema).
        *   `timestamps: true` (Generates `createdAt` and `updatedAt` logs).
        *   `versionKey: false` (Disables `__v` document tracking field).

*   #### User Model (`userModel.js`)
    Defines the user structural schema, which embeds a sub-schema to handle the shopping cart.
    *   **Sub-Schema (`cartSchema`)**:
        *   `product`: `Schema.Types.ObjectId`, references model `"product"`.
        *   `quantity`: `Number`.
    *   **User Schema Fields**:
        *   `name`: `String`, `required: [true, "Name is required"]`.
        *   `email`: `String`, `required: [true, "email is required"]`, `unique: true` (creates a database index).
        *   `password`: `String`, `required: [true, "password is required"]`.
        *   `cart`: Array of type `[cartSchema]`.

---

### 2. API Routes (`APIs/`)

*   #### Product Routes (`productAPI.js`)
    *   `POST /products`: Receives a product definition payload, creates a document via `new ProductModel(req.body)`, and saves it. Returns status `201` on success.
    *   `GET /products`: Queries the database and returns status `200` with the entire list of products.

*   #### User & Cart Routes (`userAPI.js`)
    *   `POST /users`: Handles registration.
        1.  Triggers validation via `new UserModel(req.body).validate()`.
        2.  Hashes the raw password using `bcryptjs` with $12$ salt rounds (`await hash(password, 12)`).
        3.  Replaces plain-text password with hash.
        4.  Saves the user with `{ validateBeforeSave: false }` to avoid double validation. Returns status `201`.
    *   `PUT /user-cart/userid/:userId/productid/:productId`: Handles shopping cart item addition and increments.
        1.  Checks if the user and product exist; returns `404` if either is missing.
        2.  Queries user cart using `UserModel.findOne({ _id: userId, "cart.product": productId })`.
        3.  If product is not yet in cart, appends it with quantity $1$ using `$push`:
            `{$push: { cart: { product: productId, quantity: 1 } }}`.
        4.  If product already exists in cart, increments quantity by $1$ using `$inc` on the matched element placeholder:
            `{$inc: { "cart.$.quantity": 1 }}`.
        5.  Returns status `200` with the modified user payload.
    *   `GET /users/:id`: Fetches user details by ID, automatically resolving references in the cart list using `.populate("cart.product", "productName price")` to return product names and prices instead of raw ObjectIds.

---

### 3. Server Configuration & Testing
*   **`server.js`**: Setup file importing `express`, mounting middleware (`express.json()`), configuring MongoDB via `mongoose.connect`, mounting `productRoute` and `userRoute`, and setting up a port listener.
*   **`req.http`**: Formatted API request script file providing mock execution lines to quickly call, register, read, add to cart, and retrieve populated profiles.
