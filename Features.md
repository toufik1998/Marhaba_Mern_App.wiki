## Features
### User Registration and Login

* Users can register with a unique email and password.
* Passwords are hashed for security.
* Users can log in to their accounts.
### Authentication

* Json Web Toke is used for user authentication.
* Custom middleware (authMiddleware.js) is implemented to protect routes that require authentication.
### CSRF Protection

* CSRF protection is implemented using the csurf middleware.
* CSRF tokens are generated for secure form submissions.

### Profile Management
##### Manager
* Web Admin: Internet portal to see new incoming orders and details assigned by Delivery Driver and statistics
* • Announcement: the manager can create meal announcements (Modify / Add / Delete).
* • User Management: the manager can manage customer/delivery information, and also he can banner accounts

##### Delivery
* • Registration: Delivery guys can register directly from the mobile app but are approved and live only after the admin approves their profile.
* • Status: Delivery person can update the customer when he/she has: a. Accepted / Rejected the reservation b. Picked up Order. vs. Delivered the Order.
* • Delivery History: The courier can track delivery history and monitor the status of each including canceled deliveries.

##### Client
* • Registration: Customers register directly through the application.
* • Order Meal: Option allowing user to order available meals
* • Delivery location: User can directly select pick up and drop off order location from the app.
* • Paiement cash: Une fois la livraison est complète, le paiement est déduit automatiquement .la facture est envoyée par e-mail et également enregistré id e – mail de l’expéditeur.
* • History: Ability to track the history of deliveries made using the application.

### Plat Management

* Manager can write, edit, and delete plates.
* Articles are stored in a database using Mongoose.
### Categories Plates Management

* Admin can create, edit, and delete categories for plates.
* Plates can be associated with categories.
### Roles Management

* Admin can add, edit, delete roles.
* Client can be a Delivery ( choice )
### Logout

* Manager, Delivery, Client, can log out from their account.
### User Deletion

* Clients, Delivery can delete their accounts, with a confirmation step.