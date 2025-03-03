Updated Clothing Store Application Documentation

### 1. Introduction

This project is an object-oriented application that simulates a clothing store. It demonstrates OOP principles by modeling products, users, a shopping cart, and orders. The application allows customers to browse a product gallery, add and remove products from a shopping cart, and place orders. Additionally, it now includes database connectivity for product management, cart operations, and order processing.

2. Project Structure

The project consists of the following main classes:

* `product:` Represents an individual clothing item.

* `user:` Represents a customer.

* `cart: `Manages the shopping cart and integrates database operations.

* `order:` Represents an order placed by a customer.

* `OrderItems:` Models items in an order.

* `ProductManagement:` Handles product retrieval from the database.

* `OrderManagement:` Manages order creation, retrieval, and status updates.

* `OrderItemsManagement: `Fetches order items from the database.

* `UserManagement:` Handles user-related database operations.

* `DatabaseConnection:` Establishes a connection to the database.

Main: The entry point of the application that simulates the shopping process.

### 3. Class Descriptions and New Features

**3.1 Class: product**

`Purpose`: 
Represents a clothing product in the store.
No major changes in this milestone.

**3.2 Class: user**

`Purpose`: 
Represents a customer with a shopping cart.
No changes in this milestone.

**3.3 Class: cart (Updated)**

`New Feature: `

Now integrates with a database, allowing products to be added, displayed, and removed from the cart.

`Changes:`

* addProductToCart(int productId, int userId): Now inserts the product into the cart table in the database.

* showCart(int userId): Fetches and displays products from the cart table.

* removeProduct(int productId): Still modifies the local list, but does not yet remove from the database.

**3.4 Class: order (Newly Added)**

`Purpose`: Represents an order placed by a user.

`Attributes`:

order_id, user_id, total_price, payment_method, payment_status, delivery_address, delivery_status, items

`Methods`:

* Constructor for initializing orders.
* Getters for retrieving order details.
* toString() method for displaying order information.

**3.5 Class: OrderItems (Newly Added)**

`Purpose`: Represents individual items within an order.

`Attributes`:
product_id, quantity, price

`Methods`:

* Constructor for initializing order items.
* Getters for retrieving product details.

**3.6 Class: OrderManagement (Newly Added)**

`Purpose`: Handles order creation, retrieval, and status updates.

`New Features`:

* CreateOrder(order): Saves an order to the database and returns the generated order_id.
* getOrder(int order_id): Retrieves an order and its items from the database.
* ChangePaymentStatus(int order_id, String payment_status): Updates the payment status.
* ChangeDeliveryStatus(int order_id, String delivery_status): Updates the delivery status.

**3.7 Class: OrderItemsManagement (Newly Added)**

`Purpose`: Retrieves order items from the database.

`Method`:

* getItems(int order_id): Fetches all items belonging to a specific order.

**3.8 Class: ProductManagement (Newly Added)**

`Purpose`: Manages products stored in the database.

`New Feature`:

* getAllProducts(): Retrieves all products from the products table.

**3.9 Class: UserManagement (Newly Added)**

`Purpose`: Manages user-related database operations.

`New Feature`:

* addUser(user): Inserts a new user into the users table.

**3.10 Class: DatabaseConnection (Newly Added)**

`Purpose`: Establishes and maintains a connection with a PostgreSQL database.

**3.11 Class: Main (Updated)**

`Changes`:

* Fetches products from the database instead of hardcoding them.
* Adds users to the database.
* Demonstrates cart functionality using database operations.
* Implements order creation and retrieval.
* Updates order payment and delivery statuses.

### 4. How to Run the Application

* 4.1 Set Up the Database Connection

Ensure you have PostgreSQL running.

Update DatabaseConnection.java with the correct database credentials.

* 4.2 Compile and Run the Application

_javac *.java_
_java Main_

* 4.3 Expected Output

Displays available products.
Adds products to the cart.
Displays the cart contents.
Creates and stores an order in the database.
Retrieves and displays the order details.
Updates and confirms order status changes.

### 5. Design Considerations

1. Encapsulation: Private attributes with public getters ensure data safety.
1. Database Integration: Products, cart, and orders are now managed through a PostgreSQL database.
1. Extensibility: Future features such as authentication, GUI, and inventory management can be easily added.

### 6. Future Improvements (Next Milestone)

**6.1 GUI Integration**

Connect the backend with a Graphical User Interface (GUI) built in Android Studio.
Display products dynamically from the database.
Implement interactive shopping cart management.

**6.2 Inventory Management for Admins**

Develop admin functionality to:
Add new products to the store.
Update product details.
Remove products from the inventory.

**6.3 Further Enhancements**

Improve error handling for invalid user actions.
Implement a login system for multiple user roles (customer/admin).
Optimize database queries for efficiency.

### 7. Conclusion
This milestone introduced database integration, enabling dynamic product management, shopping cart operations, and order processing. The next milestone will focus on GUI development and admin inventory management, making the system more interactive and user-friendly.
