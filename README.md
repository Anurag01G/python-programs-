
import json
from datetime import date

FILE = "items.json"

# Load previously saved items
def load_items():
    try:
        with open(FILE, "r") as f:
            return json.load(f)
    except:
        return []

# Save items permanently
def save_items(items):
    with open(FILE, "w") as f:
        json.dump(items, f, indent=4)

# Add a new item
def add_item(items):
    name = input("Enter item name: ")
    reason = input("When do you need it? ")

    item = {
        "name": name,
        "reason": reason,
        "date": str(date.today()),
        "done": False
    }

    items.append(item)
    save_items(items)

    print("Item added successfully!")

# Display checklist
def show_items(items):
    if not items:
        print("No items available!")
        return

    print("\n--- YOUR CHECKLIST ---")

    for i, item in enumerate(items):
        status = "Done" if item["done"] else "Pending"

        print(i + 1, ".", item["name"],
              "|", item["reason"],
              "|", status)

# Mark item as completed
def complete_item(items):
    show_items(items)

    if not items:
        return

    try:
        n = int(input("\nEnter item number: "))

        if 1 <= n <= len(items):
            items[n - 1]["done"] = True
            save_items(items)
            print("Item marked as completed!")
        else:
            print("Invalid item number!")

    except ValueError:
        print("Please enter a valid number!")

# Show pending items
def pending_items(items):
    print("\n--- ITEMS TO REMEMBER ---")

    found = False

    for item in items:
        if not item["done"]:
            print("-", item["name"], ":", item["reason"])
            found = True

    if not found:
        print("All items completed!")

# Main program
items = load_items()

while True:

    print("\n===== FORGETLESS =====")
    print("1. Add New Item")
    print("2. View Checklist")
    print("3. Mark Item Completed")
    print("4. Show Pending Items")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_item(items)

    elif choice == "2":
        show_items(items)

    elif choice == "3":
        complete_item(items)

    elif choice == "4":
        pending_items(items)

    elif choice == "5":
        print("Thank you for using ForgetLess!")
        break

    else:
        print("Invalid choice!")
        
