# NaijaStay-Hotel-SQL-Project
## SQL analysis of hotel operations using MySQL, covering bookings, revenue, guest behaviour and service requests.

## PROJECT OVERVIEW
The NaijaStay Hotel SQL Project is a data analysis project focused on examining hotel operations and performance using SQL in MySQL Workbench.

NaijaStay Hotel provided five datasets containing information about guests, rooms, bookings, payments, and service requests. The aim of the project is to transform these raw datasets into useful business insights that can help management understand booking patterns, revenue performance, customer contributions, room performance, and service request resolution.

## BUSINESS PROBLEM
NaijaStay Hotel has separate records for guests, rooms, bookings, payments, and service requests, making it difficult for management to get a clear, big-picture view of the business. Because this data has not been combined and analyzed, management cannot easily identify their most profitable customers, see which room types bring in the most revenue, or spot delays in how guest requests are handled, limiting their ability to make smart decisions that increase revenue and keep guests happy.

## BUSINESS QUESTIONS
To address management's core objectives, this analysis answers the following key business questions grouped by strategic focus area:

### Booking Performance & Revenue
1. How many bookings were successfully completed versus cancelled?
2. What is the total expected revenue from completed bookings, and how much actual revenue has been collected through confirmed payments?
3. Which completed bookings generated above-average room bills, and how does each individual booking compare against the overall average booking value?
4. What is the distribution of stay durations across completed bookings (categorized as short, medium, and long stays)?

### Customer Value & Retention
1. Who are the top five highest-spending guests based on confirmed payments, and how many paid bookings did each make?
2. How do guests rank in terms of total completed bookings?
3. Which guests are repeat customers (with at least two completed bookings), and how much total revenue has each repeat guest contributed?
4. What is the most recent booking activity recorded for each guest?

### Room Type Profitability
How do the different room types rank in terms of total expected revenue generated from completed bookings?

### Service Efficiency & Operations
What is the average resolution time across different types of guest service requests, and which request category takes the longest to resolve?

## DATASET AND SCHEMA OVERVIEW
The project utilizes five relational tables imported from CSV files into the naijastay_hotel database:

* guests: Customer demographic and segmentation details (guest_id, first_name, last_name, city, customer_segment, etc.).
* rooms: Room inventory and classification (room_id, room_type, etc.).
* bookings: Reservation records (booking_id, guest_id, room_id, booking_date, check_in_date, check_out_date, booking_status, booking_channel, nightly_rate_ngn, discount_pct).
* payments: Transaction records (payment_id, booking_id, amount_ngn, payment_status, etc.).
* service_requests: Guest support logs (request_id, booking_id, service_type, request_status, resolution_minutes, etc.).

## DATA  CLEANING AND EPARATION
### Database Setup, Table Creation & CSV Import

Created the naijastay_hotel database, selected it using USE, defined schemas with appropriate data types and primary keys, and imported the five raw CSV datasets.

<img width="968" height="580" alt="image" src="https://github.com/user-attachments/assets/397b3e97-8040-4307-82e8-1942b241d453" />
(Repeated for guests, rooms, payments, and service_requests tables)

### Creating Backup Tables

To preserve data integrity and keep the original imported tables untouched, full backup copies (*_backup) were created prior to executing any data transformations.

<img width="895" height="566" alt="image" src="https://github.com/user-attachments/assets/dd835bb2-72cd-4a34-aded-3090bfd33fc9" />

### Standardizing Text Values

Inconsistent casing and leading/trailing spaces in text fields (such as booking_channel, city, and customer_segment) were cleaned using UPPER() and TRIM(), and stored in dedicated *cleaned working tables (bookingscleaned, guestscleaned, roomscleaned, paymentscleaned, service_requestscleaned).

<img width="824" height="554" alt="image" src="https://github.com/user-attachments/assets/4f1c7ef8-78e7-4568-b9aa-96fe66b9ac70" />

### Calculating Stay Duration & Expected Room Bill

Using DATEDIFF(), the number of nights per booking was calculated alongside the net expected room bill after applying the percentage discount.

<img width="919" height="576" alt="image" src="https://github.com/user-attachments/assets/c587435a-ef5e-42b8-af2c-2f65e67abb5e" />

<img width="828" height="589" alt="image" src="https://github.com/user-attachments/assets/8125ea87-8148-423f-b182-8b3df4b7695a" />

## Exploratory Data Analysis & Business Insights

### Completed vs. Cancelled Bookings & Total Expected Revenue

Evaluated the overall booking conversion and revenue generation by determining the exact count and share of completed versus cancelled bookings, alongside the total expected room revenue from completed stays.

<img width="975" height="600" alt="image" src="https://github.com/user-attachments/assets/33c77ac7-16ca-4f21-91dd-d8e64008ba8e" />
<img width="845" height="648" alt="image" src="https://github.com/user-attachments/assets/62dbe997-f8fe-4e4e-8ade-c221858f83fa" />
<img width="828" height="589" alt="image" src="https://github.com/user-attachments/assets/237ef234-b6f3-44e9-a23d-ef2f6523ba01" />
Results:
Completed Bookings: 420 out of 480 total bookings (87.5% completion rate)
Cancelled Bookings: 60 out of 480 total bookings (12.5% cancellation rate)
Total Expected Bill (Completed): ₦117,924,920.00

### Top 5 Highest-Spending Guests

Identified the hotel's top five revenue-generating guests by joining guest profiles with completed booking records to evaluate each top customer's booking frequency and total spend.

<img width="858" height="656" alt="image" src="https://github.com/user-attachments/assets/bf2dc18f-bcec-4f13-8292-5d41a36c0fc9" />
<img width="856" height="454" alt="image" src="https://github.com/user-attachments/assets/a2a35419-85dc-4ed2-9321-0a55e71fac82" />

### Above-Average Completed Bookings
Filter for completed bookings that generated above-average room revenue by comparing each stay's expected bill against the overall average.

<img width="789" height="617" alt="image" src="https://github.com/user-attachments/assets/8ba5a402-06ca-4bfd-abfb-ab176c6b14f3" />

<img width="765" height="494" alt="image" src="https://github.com/user-attachments/assets/5fcdc2ce-5ecf-4dee-8ad9-ade320b3c7b4" />

### Individual Booking Bill vs. Overall Average
Benchmark individual booking performance by displaying each completed reservation's expected room bill directly alongside the hotel-wide average bill using an aggregate window function.

<img width="731" height="515" alt="image" src="https://github.com/user-attachments/assets/8d11c1c4-ddbc-464d-bdb3-1c6df43f0dc0" />
Results:
Displays all 420 completed bookings side-by-side with the overall benchmark average of ₦280,773.62.

### Ordering Guest Bookings from Newest to Oldest
Track booking recency and reservation sequences per customer by partitioning booking records by guest and numbering them chronologically from most recent to oldest using ROW_NUMBER().

<img width="755" height="563" alt="image" src="https://github.com/user-attachments/assets/9937833e-d80c-4125-82f0-16861a5a43ab" />

### Ranking Guests by Completed Bookings
Measure customer booking frequency and loyalty by ranking all guests from highest to lowest based on their total number of completed stays using RANK

<img width="655" height="557" alt="image" src="https://github.com/user-attachments/assets/e173516e-9321-4495-9f72-6069492831da" />

### Room Type Revenue Ranking
Determine which accommodation tiers drive the most revenue by joining room categories with completed bookings and ranking each room type by total expected revenue using DENSE_RANK()

<img width="650" height="568" alt="image" src="https://github.com/user-attachments/assets/d945a44c-44ed-4ff1-ae33-21af34549dd7" />
<img width="666" height="578" alt="image" src="https://github.com/user-attachments/assets/eb5d4bc6-a36f-4bc0-828a-205ad1c75caf" />

### Stay Duration Segmentation
Understand guest length-of-stay patterns by categorizing completed bookings into Short (1–2 nights), Medium (3–5 nights), and Long (6+ nights) stays using conditional CASE logic and counting the volume in each group.

<img width="830" height="701" alt="image" src="https://github.com/user-attachments/assets/026f584d-74c2-461a-97e5-1ee3c503578a" />

### Repeat Guests & Total Revenue Contributed
Assess customer retention and lifetime revenue value by using Common Table Expressions (CTEs) to isolate repeat guests (those with at least two completed bookings) and calculate the total confirmed payments received from each.

<img width="631" height="510" alt="image" src="https://github.com/user-attachments/assets/822f1bd2-7864-4f7b-aba5-b9440c130ad9" />
<img width="820" height="530" alt="image" src="https://github.com/user-attachments/assets/b7b704c3-8c09-455d-a091-d787acb32581" />

### Service Request Resolution Efficiency
Evaluate operational responsiveness and identify service bottlenecks by calculating the average resolution time (in minutes) for completed guest service requests across each service category.

<img width="737" height="607" alt="image" src="https://github.com/user-attachments/assets/9e38c899-3113-4008-a9de-45c7c25b819f" />

### Key Findings
* Strong Booking Completion Rate: Out of 480 total bookings, 420 (87.5%) were successfully completed, while 60 (12.5%) were cancelled.
  
* Total Expected Revenue & Average Spend: Completed bookings generated ₦117,924,920 in expected room revenue, with an average spend of ₦280,773.62 per completed stay.
  
* Suite Rooms Drive the Most Revenue: Suite rooms brought in the highest revenue at ₦33,315,062.50, followed closely by Executive (₦29,205,000.00), Standard (₦29,146,507.50), and Deluxe (₦26,258,350.00) rooms.

* Medium Stays Are Most Common: Most guests stay between 3 to 5 nights (225 bookings), followed by short stays of 1 to 2 nights (161 bookings), while long stays of 6 nights or more are the least common (34 bookings).

* Top-Spending Guests: Esther Iheanacho is the highest-spending guest with ₦2,117,000.00 across 2 completed stays, followed by Daniel Okeke (₦1,955,887.50) and Samuel Lawal (₦1,869,500.00).

* Housekeeping Takes the Longest to Resolve: Housekeeping requests have the longest average resolution time at 120.65 minutes (~2 hours), followed closely by Laundry (119.63 minutes) and Maintenance (119.58 minutes), whereas Airport Pickup is the fastest at 109.62 minutes.

### Recommendations
* Promote Suite & Executive Rooms: Focus marketing campaigns and special packages on Suite and Executive rooms, as they generate the highest total revenue for the hotel.
* Introduce Extended-Stay Discounts: Since 3-to-5-night stays are already popular, offer a small discount or free perk (like complimentary breakfast or airport pickup) for booking a 6th night to encourage guests to extend medium stays into long stays.
* Create a VIP Loyalty Program: Reward top-spending and repeat guests (such as Esther Iheanacho, Daniel Okeke, and Samuel Lawal) with exclusive perks, room upgrades, or priority check-in to keep them coming back.
* Speed Up Housekeeping & Laundry Turnaround: Review staffing schedules and workflows in the Housekeeping and Laundry departments—especially during peak check-out and check-in windows—to bring resolution times under 90 minutes.
* Reduce Booking Cancellations: Send automated booking reminders and offer flexible rescheduling options before check-in to convert a portion of the 12.5% cancelled bookings into completed stays.

### Conclusion
By consolidating and analyzing NaijaStay Hotel's five operational datasets in MySQL, this project successfully transformed raw, disconnected records into clear business intelligence. The analysis shows that NaijaStay Hotel maintains a strong booking completion rate (87.5%) and generates substantial revenue from Suite and Executive rooms as well as repeat, high-value guests. At the same time, addressing operational delays in Housekeeping and Laundry and introducing targeted promotions for extended stays will help the hotel improve guest satisfaction, reduce cancellations, and maximize overall profitability.

### Tools & Technologies Used
* Database Management System: MySQL Server 8.0
* SQL IDE / Query Environment: MySQL Workbench
* Data Sources: Five relational CSV datasets (guests, rooms, bookings, payments, and service_requests)
* SQL Techniques Applied:
* Data Definition & Manipulation (CREATE DATABASE, CREATE TABLE, UPDATE, SET SQL_SAFE_UPDATES)
* Text & Date Functions (UPPER(), TRIM(), DATEDIFF(), CONCAT(), ROUND())
* Table Joins & Aggregations (LEFT JOIN, RIGHT JOIN, SUM(), AVG(), COUNT(), GROUP BY, HAVING)
* Conditional Logic & Subqueries (CASE WHEN, scalar subqueries, COALESCE())
* Common Table Expressions (WITH / CTEs)
* Window Functions (AVG() OVER(), ROW_NUMBER(), RANK(), DENSE_RANK())

