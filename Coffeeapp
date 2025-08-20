

class Coffee:
    # initialize the coffee and price
    def __init__(self, name, price):
        self.name = name
        self.price = price

class Order:
    # initialize the order with an empty list of coffees
    def __init__(self):
        self.items = []

    # add a coffee to the order
    def add_item(self, coffee):
        self.items.append(coffee)
        print(f"Added {coffee.name} to the order.")

    # calculate the total price of the order
    def total_price(self):
        return sum(item.price for item in self.items)

    # show order details
    def show_order(self):
        if not self.items:
            print("Your order is empty. Please add something to your order")
            return
        print("\nYour Order:")
        for i, item in enumerate(self.items, 1):
            print(f"{i}. {item.name} - ${item.price:.2f}")
        print(f"Total Price: ${self.total_price():.2f}\n")

    # handle the checkout process
    def checkout(self):
        if not self.items:
            print("Your order is empty. Please add something to your order.")
            return
        self.show_order()
        confirm = input("Do you want to proceed to checkout? (yes/no): ").strip().lower()
        if confirm == 'yes':
            print("Thank you for your order!")
            self.items.clear()
        else:
            print("Order cancelled. You can continue adding items.")

# display menu and handle user input
                
    def main():
        menu = [
            Coffee("Espresso", 2.50),
            Coffee("Latte", 3.00),
            Coffee("Cappuccino", 3.50),
            Coffee("Americano", 2.00),
            Coffee("Mocha", 3.75),
            Coffee("Flat White", 3.25)        
        ]
    
        Order = Order()
    
        # User interaction loop
        while True:
            print("\nCoffee Menu:")
            for i, coffee in enumerate(menu, 1):
                print(f"{i}. {coffee.name} - ${coffee.price:.2f}")
            print("7. View Order")
            print("8. Checkout")
            print("9. Exit")
    
            choice = input("Please select an option (1-6, 7-9): ")
    
            if choice in [str(i) for i in range(1, 7)]:
                selected_coffee = menu[int(choice) - 1]
                order.add_item(selected_coffee)
            elif choice == '7':
                order.show_order()
            elif choice == '8':
                order.checkout()
            elif choice == '9':
                print("Thank you for using the Coffee App!")
                break
            else:
                print("Invalid choice. Please try again.")
    
    if __name__ == "__main__":
        main()
