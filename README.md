
## Project Name: 
### Football Ticket Booking System




### 🚀 Explanation

### Query 1: Retrieve all upcoming football matches belonging to the 'Champions League' where the match status is 'Available'.
```
SELECT
    match_id,
    fixture,
    base_ticket_price
FROM Matches
WHERE tournament_category = 'Champions League'
  AND match_status = 'Available';

```
- tournament_category = 'Champions League' filters only Champions League matches.
- match_status = 'Available' excludes matches that are sold out or selling fast.
- The SELECT clause returns only the required columns.

### Query 2: Search for all users whose full names start with 'Tanvir' or contain the phrase 'Haque' (case-insensitive).
```
  SELECT
    user_id,
    full_name,
    email
FROM Users
WHERE full_name ILIKE 'Tanvir%'
   OR full_name ILIKE '%Haque%';

```
- ILIKE 'Tanvir%' → finds names that start with Tanvir.
- ILIKE '%Haque%' → finds names that contain Haque anywhere in the name.
- OR combines both conditions.
- ILIKE performs a case-insensitive search (e.g., tanvir, TANVIR, Tanvir all match).

### Query 3: Retrieve all booking records where the payment status is missing (NULL), replacing the empty result with 'Action Required'.
```
    SELECT
    booking_id,
    user_id,
    match_id,
    COALESCE(payment_status, 'Action Required') AS systematic_status
FROM Bookings
WHERE payment_status IS NULL;

```
- payment_status IS NULL → selects only incomplete bookings (like booking 504)
- COALESCE(payment_status, 'Action Required') → replaces NULL with a meaningful label
- Alias systematic_status matches the required output column name

### Query 4: Retrieve match booking details along with the User's full name and the scheduled Match fixture teams.
```
    SELECT
    b.booking_id,
    u.full_name,
    m.fixture,
    b.total_cost
FROM Bookings b
INNER JOIN Users u
    ON b.user_id = u.user_id
INNER JOIN Matches m
    ON b.match_id = m.match_id;

```
- Bookings b → base table (contains transaction info)
- Users u → gives full_name
- Matches m → gives fixture
- INNER JOIN ensures only valid linked records are returned


### Query 5: Display a comprehensive list of all users and their booking IDs, ensuring that fans who have never bought a ticket are still listed.
```
SELECT
    u.user_id,
    u.full_name,
    b.booking_id
FROM Users u
LEFT JOIN Bookings b
    ON u.user_id = b.user_id
ORDER BY u.user_id, b.booking_id;

```
- Users u is the main table → ensures every user is included
- LEFT JOIN Bookings b → attaches bookings if they exist
- If a user has no booking, b.booking_id becomes NULL
- ORDER BY keeps output structured like the sample

### Query 6: Find all ticket bookings where the total cost is strictly higher than the average cost of all ticket bookings.
```
   SELECT
    booking_id,
    match_id,
    total_cost
FROM Bookings
WHERE total_cost > (
    SELECT AVG(total_cost)
    FROM Bookings
);

```
- SELECT AVG(total_cost) FROM Bookings
- computes the average cost of all bookings
Outer query filters:
- only bookings where total_cost is strictly greater than average
- This is a classic subquery filtering pattern

### Query 7:  Retrieve the top 2 most expensive matches sorted by base ticket price, skipping the absolute highest premium match.
```
    SELECT
    match_id,
    fixture,
    base_ticket_price
FROM Matches
ORDER BY base_ticket_price DESC
OFFSET 1
LIMIT 2;

```
- ORDER BY base_ticket_price DESC
- ranks matches from most expensive to cheapest
OFFSET 1
- skips the absolute highest priced match (150 → Real Madrid vs Barcelona)
LIMIT 2
- returns the next top 2 matches


