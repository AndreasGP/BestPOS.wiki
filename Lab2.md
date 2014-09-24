# Requirements Specification
## Use case: Billing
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
a. Client wants to split a bill<p>
  1. Waiter splits the bill accordingly in the service terminal<p>
  2. Clients make payments<p>
  3. Waiter closes the bill once all payments are done<p>
b. Client wants to leave the bill opened<p>
  1. Client makes more orders<p>
  2. Client makes a payment once he wants to leave<p>
  3. Waiter closes the bill<p>