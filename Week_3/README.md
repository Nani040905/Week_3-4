# Assignment 3: Node.js/Express APIs & MongoDB

This folder demonstrates two phases of backend RESTful API construction. It covers Express server structure, routing, middleware integration, and database operations with MongoDB and Mongoose.

---

## Detailed Backend Architecture

### Phase 1: Local In-Memory Express API (`/30_1_26/user-product-api-local-data`)
An Express server executing RESTful actions against local data structures.

*   #### Server Configuration (`server.js`)
    *   Initializes express (`import express from 'express'`).
    *   Mounts body parser middleware (`express.json()`).
    *   Mounts the routes: `/product-api` maps to `productApp`, and `/user-api` maps to `userApp`.
    *   Binds server to port `4000`.

*   #### Product API Routes (`APIS/productAPI.js`)
    Stores products in a local array: `let products = []`.
    *   `GET /products`: Returns `200 OK` with JSON array of all local product items.
    *   `GET /products-id/:id`: Pulls `:id` from parameters, converts it to a number, and searches the array using `.find()`. Returns `200 OK` if found, or `404 Not Found` if missing.
    *   `GET /products-brand/:brand`: Filters the products array by brand. Returns `200 OK` or `404 Not Found` if no products match.
    *   `POST /products`: Appends the request body JSON directly into the products array. Returns `210 Created`.
    *   `PUT /products`: Receives a product update object, locates the item by `productId`, and replaces it in the array via `products.splice(index, 1, modifiedObj)`. Returns `200 OK` or `404 Not Found`.
    *   `DELETE /products/:id`: Locates the index of the product matching `:id` and removes it via `splice`. Returns `200 OK` along with the deleted product info.

*   #### User API Routes (`APIS/userAPI.js`)
    Performs similar GET, POST, PUT, and DELETE operations for User objects (`{ userId, username, email }`) against a local user array.

*   #### Request Testing (`request.http`)
    Contains raw HTTP request specs to invoke every GET, POST, PUT, and DELETE route directly using VS Code's REST Client extension.

---

### Phase 2: MongoDB & Mongoose Integration (`/31_1_26/user-product-api-mongodb`)
An upgraded API refactored to use MongoDB and Mongoose schemas for persistence.

*   #### Mongoose Database Connection (`server.js`)
    *   Connects to a local/remote MongoDB instance using `mongoose.connect('mongodb://...')`.
    *   Handles asynchronous server startup only after a successful database connection.

*   #### Database Schemas (`models/`)
    *   **`productmodel.js`**: Exports Mongoose model `ProductModel`. Defines schema structure:
        *   `productId` (Number, unique index)
        *   `productName` (String, required)
        *   `price` (Number, required)
        *   `brand` (String, required)
    *   **`usermodel.js`**: Exports Mongoose model `UserModel`. Defines schema structure:
        *   `userId` (Number, unique index)
        *   `username` (String, required)
        *   `email` (String, required)

*   #### Product API Routes (`APIS/productAPI.js`)
    Refactored to handle asynchronous database operations:
    *   `POST /products`: Receives JSON body, instantiates `new ProductModel(req.body)`, and inserts it. Returns `201 Created`.
    *   `GET /products`: Asynchronously fetches all product documents with `ProductModel.find()`. Returns `200 OK`.
    *   `GET /products/:id`: Fetches a single document matching the MongoDB ObjectId via `ProductModel.findById(id)`.
    *   `PUT /products/:id`: Updates product properties via `ProductModel.findByIdAndUpdate(id, { ...updates }, { new: true })`. Returns the updated document.

*   #### MongoDB Shell Reference (`mongodb_commands.txt`)
    A reference listing common Mongo Shell commands:
    *   `show dbs`, `use dbName`, `show collections`
    *   `db.collection.find()`, `db.collection.insertOne()`, `db.collection.updateOne()`, `db.collection.deleteOne()`.
