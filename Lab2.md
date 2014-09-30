# Use cases
## Use case: Billing
### Preconditions
Waiter has access to a billing interface from which he can create new bills.
Orderable items exist in the database
### Primary actor
Waiter
### Participating actors
Client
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

2.-3.<p>
**Requires:**
All items are in the database with their corresponding ingredients.
a. Client wants to remove an ingredient from their order
  1. Client places order
  2. Client wants to remove an ingredient from their order
  3. Waiter lets the chef know what to exclude from the dish

9.-10.<p>
**Requires:**
A remote to send feedback to the restaurant database.
Waiters are defiend in the restaurant database.

a. Client wishes to leave feedback on the waiter
  1. Waiter closes the bill
  2. Client wished to leave feedback
  3. Waiter brings a small electronic device to rate the service
  4. Client rates the service on scale from 1 to 10
  5. Client leaves

## Use case: Ordering from warehouse
### Preconditions
Storage quantities are logged and available to the staff.
Managers and head waiters have an interface to view stock and to order from suppliers.
Suppliers are inserted into the database.
Items are inserted into the database.
### Primary actor
Manager or Head Waiter
### Main success scenario
1. Manager/head waiter is alerted that the quantity of an item is low in their storage
2. Manager/head waiter opens an interface to order more
3. Manager/head waiter enters a quantity and chooses a supplier
4. Manager/head waiter sends the order
5. Order is sent via email to the supplier and set to 'ordered' status.
6. Order is verified by the supplier
7. Order is delivered to the restaurant
8. Manager/head waiter closes the offer by setting it to 'delivered' status.

## Use case: Bonuses calculation
### Preconditions

Waiters are inserted into the database.
Manager and administrator have an interface to view bonuses.
### Primary actor
Client
### Participating actors
Waiter, Manager, Administrator
### Main success scenario
1. Client finishes their meal
2. Waiter lets the client pay for their meal
3. Waiter offers the client to leave feedback
4. Client agrees
5. Client inputs a rating of 1 to 10 on a remote.
6. The rating is added to the restaurant database with time, waiter id and rating
7. At end of each month, bonuses are calculated based on number of tables served and feedback
8. Manager reviews generated bonuses
9. Manager sends generated bonuses to administrator
10. Bonuses are added to salaries.

### Extensions
1. Client finishes their meal
2. Waiter lets the client pay for their meal
3. Waiter offers the client to leave feedback
4. Client refuses

## Use case: Restaurant reports
### Preconditions
There is a database for sales data.
Restaurants and restaurant groups are inserted to database.
Reports are generated using template.
### Primary actor
Administrator
### Main success scenario
1. Restaurants log their sales and employees activity
2. Administration selects a restaurant/restaurant group
3. Administration chooses to generate a report
4. A report is generated
5. Administration reviews the report

## Use case: Patron email service
### Preconditions
A client has opened a client card in the restaurant chain.
Client's email address is correct.
Head waiter has entered weekly offers.
An email template has been defined by a head waiter.
### Primary actor
Head waiter
### Main success scenario
1. Head waiter enters weekly offers.
2. Head waiter creates an email template.
3. Automated process autoexecutes every 7 days.
4. Process generates an email based on the template and weekly offers.
5. Generated email is sent to clients.

# Class model
https://api.genmymodel.com/projects/_bJ5YoD5QEeSn3ZXpVIPWYw/diagrams/_bJ5_sT5QEeSn3ZXpVIPWYw/jpeg

# Project plan
Plan:
https://docs.google.com/spreadsheets/d/18Bgt5EDWyNFuso956DWBRbRM-pJPsJG7fnwb7YFUoEg/edit?usp=sharing

We got 452 hours in total, which is roughly equal 3 months of full time work for 1 person or 3 weeks for a team of 4, taking into account that some tasks will most likely take a while longer due to low level of expertise, that initial work can't be done concurrently and the software is going to need to be tested , it would be safe to say that in reality, it would take us around 3 or 4 months to finish the whole project(with current requirements). I think we would be able to do a initial release(73h P1 tasks + QA testing) after 1 month by November 1st 2014. P1 + P2 would probably take around 2 months and P3, P4 both adding another month to the development time.