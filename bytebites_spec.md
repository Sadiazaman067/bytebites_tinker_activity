## Candidate Classes
- Customer
- MenuItem
- Menu
- Order
- PaymentSystem

> Note: `MenuItem` is added as an auxiliary class required by `Menu` and `Order` to properly model individual food items described in the spec.

## Client Feature Request
We need to build the backend logic for the ByteBites app. The system needs to manage our customers, tracking their names and their past purchase history so the system can verify they are real users.

These customers need to browse specific food items (like a "Spicy Burger" or "Large Soda"), so we must track the name, price, category, and popularity rating for every item we sell.

We also need a way to manage the full collection of items — a digital list that holds all items and lets us filter by category such as "Drinks" or "Desserts".

Finally, when a user picks items, we need to group them into a single transaction. This transaction object should store the selected items and compute the total cost.

## UML Class Diagram

```mermaid
classDiagram
    class Customer {
        +String name
        +List~Order~ purchaseHistory
        +verifyUser() Boolean
        +getPurchaseHistory() List~Order~
    }

    class MenuItem {
        +String name
        +Double price
        +String category
        +Double popularityRating
    }

    class Menu {
        +List~MenuItem~ items
        +filterByCategory(category: String) List~MenuItem~
        +addItem(item: MenuItem) void
        +getAllItems() List~MenuItem~
    }

    class Order {
        +List~MenuItem~ selectedItems
        +Double totalCost
        +addItem(item: MenuItem) void
        +removeItem(item: MenuItem) void
        +computeTotal() Double
    }

    class PaymentSystem {
        +processPayment(order: Order, customer: Customer) Boolean
        +generateReceipt(order: Order) String
    }

    Customer "1" --> "0..*" Order : has purchase history
    Menu "1" *-- "1..*" MenuItem : contains
    Order "1" o-- "1..*" MenuItem : includes
    PaymentSystem ..> Order : processes
    PaymentSystem ..> Customer : validates
```

