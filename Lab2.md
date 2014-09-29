# Requirements Specification
## Use case: Billing
###TODO: Removing ingredients from order
### Preconditions
Waiter has access to a billing interface from which he can create new bills.
Orderable items exist in the database
### Primary actor
Waiter
### Main success scenario
1. Client arrives
2. Client places order
3. Waiter recieves order
4. Waiter creates a bill
5. Food is made
6. Waiter serves the food to client
7. Client eats
8. Client makes a payment
9. Waiter closes the bill
10. Client leaves

### Extensions
8.-9.<p>
a. Client wants to split a bill
  1. Waiter splits the bill accordingly in the service terminal
  2. Clients make payments
  3. Waiter closes the bill once all payments are done

b. Client wants to leave the bill opened
  1. Client makes more orders
  2. Client makes a payment once he wants to leave
  3. Waiter closes the bill

c. Client wants to remove an ingredient from their order
  1.

## Use case: Ordering from warehouse
### Preconditions
Storage quantities are logged and available to the staff.
Managers and head waiters have an interface to view stock and to order from suppliers.
Suppliers are inserted into the database.
Items are inserted into the database.
### Main success scenario
1. Manager/head waiter is alerted that the quantity of an item is low in their storage
2. Manager/head waiter opens an interface to order more
3. Manager/head waiter enters a quantity and chooses a supplier
4. Manager/head waiter sends the order
5. Order is sent via email to the supplier and set to 'ordered' status.
6. Order is verified by the supplier
7. Order is delivered to the restaurant
8. Manager/head waiter closes the offer by setting it to 'delivered' status.

## Use case: Client feedback and bonuses

## Use case: Restaurant reports

## Use case: Patron email service