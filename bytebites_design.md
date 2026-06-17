classDiagram
    class Customer {
        -str name
        -list~Order~ purchase_history
        +verify_user() bool
        +get_purchase_history() list~Order~
        +add_order(order: Order) void
    }

    class MenuItem {
        +str name
        +float price
        +str category
        +float popularity_rating
    }

    class Menu {
        -list~MenuItem~ items
        +add_item(item: MenuItem) void
        +remove_item(item: MenuItem) void
        +filter_by_category(category: str) list~MenuItem~
        +get_all_items() list~MenuItem~
    }

    class Order {
        -Customer customer
        -list~MenuItem~ selected_items
        +add_item(item: MenuItem) void
        +remove_item(item: MenuItem) void
        +compute_total() float
    }

    class PaymentSystem {
        +process_payment(order: Order, customer: Customer) bool
        +generate_receipt(order: Order) str
    }

    Customer "1" --> "0..*" Order : places
    Order "1" --> "1" Customer : placed by
    Menu "1" *-- "1..*" MenuItem : contains
    Order "1" o-- "1..*" MenuItem : includes
    PaymentSystem ..> Order : processes
    PaymentSystem ..> Customer : validates
