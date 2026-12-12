# Ordering System Api

## Purpose
- A small ordering system API with a database to handle simple shop task such as viewing products, 
placing an order, viewing an order and updating order's status

## Version 1 features
- View Products
- Place Orders
- View Orders
- Update Order's Status
- Product Creation

## Version 2 features
- Cancel orders
- Restore product stock when an order is cancelled
- Deactivate products so they are hidden from customers and cannot be ordered
- Delete products that have no order history

## Rules
- An order must contain at least one item
- Product prices must be greater than zero
- The quantity of each item in an order must be greater than zero
- An order cannot exceed the available stock
- An order keeps the product's price from the time it was placed

## Additional rules
- A completed order cannot be cancelled
- Cancelling an order more than once does not restore stock more than once
- A product with order history cannot be deleted; it can be deactivated instead
- Deactivated products cannot be ordered

## Data model
- **Product:** Id, name, price, stock quantity
- **Order:** Id, placed time, status
- **OrderItem:** order Id, product Id, quantity, price per item when ordered
- An order can contain multiple order items. Each order item refers to one product.

## API endpoints

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/products` | List products |
| GET | `/products/{id}` | Get one product |
| GET | `/orders` | List orders |
| POST | `/products` | Add a product to the catalog |
| POST | `/orders` | Place an order |
| GET | `/orders/{id}` | Get one order |
| PATCH | `/orders/{id}/status` | Update an order's status |

To place an order, send product IDs and quantities. The API checks stock and records each product's price at order time.

## Out of scope
- User Accounts
- Payments
- Frontend
