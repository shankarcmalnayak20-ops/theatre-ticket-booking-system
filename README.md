# **Theatre Ticket Booking Management System**

A RESTful backend application developed using Spring Boot and MySQL to manage theatre ticket bookings efficiently. It supports creating, viewing, updating and cancelling bookings, automatic total amount calculation, and report generation by show date, movie name and customer name. All APIs can be tested through Swagger UI.

**Student:** SHANKAR H C
**USN:** 4AL24CS180

---

## **Features**

- Create a new theatre ticket booking.
- View all theatre bookings.
- Get booking details by ID.
- Update an existing booking.
- Cancel (delete) a booking.
- Automatically calculate the total amount (`SeatsBooked × UnitPrice`).
- Configurable ticket price through `application.properties`.
- Generate reports by show date.
- Generate reports by movie name.
- Generate reports by customer name.
- Interactive API documentation and testing using Swagger UI.
- Automatic database and table creation using Hibernate.
- Proper HTTP status codes for every operation.

---

## **Technologies Used**

| Technology | Purpose |
|---|---|
| Java 21 | Programming language and runtime |
| Spring Boot | Building the RESTful backend application |
| Spring Web (Spring MVC) | REST controllers and HTTP handling |
| Spring Data JPA | Database operations and ORM |
| Hibernate | Automatic table creation/update |
| MySQL 8 | Relational database |
| Swagger UI (OpenAPI) | API documentation and testing |
| Maven | Dependency management and build tool |
| Eclipse / Spring Boot IDE | Development environment |

---

## **Booking Details**

The system manages the following information:

- Booking ID (auto-generated)
- Customer Name
- Movie Name
- Show Date
- Show Time
- Seats Booked
- Total Amount

---

## **Ticket Price Calculation**

The default ticket price is **Rs.150 per seat**, configured in `application.properties`:

```properties
theatre.ticket.unit-price=150
```

**Formula:**

```text
TotalAmount = SeatsBooked × UnitPrice
```

**Example:**

```text
SeatsBooked = 3
UnitPrice   = Rs.150
TotalAmount = 3 × 150 = Rs.450
```

To use a different ticket price, change the value of `theatre.ticket.unit-price` and restart the application.

---

## **Date and Time Format**

| Field | Format | Example |
|---|---|---|
| Show Date | `yyyy-MM-dd` | `2026-11-20` |
| Show Time | `HH:mm` (24-hour) | `18:30` |

> Do **not** use `6:30 PM`. Always use the 24-hour format.

---

## **Database**

| Item | Value |
|---|---|
| Database name | `theatre_booking_db` |
| Table name | `TheatreBookings` |

- The database is created automatically through the JDBC URL.
- Hibernate automatically creates/updates the `TheatreBookings` table.
- No manual table creation is required.

---

## **Prerequisites**

- Java 21
- Maven
- MySQL 8 (service **MySQL80** must be running)
- Eclipse IDE or any Spring Boot compatible IDE

---

## **How to Run**

1. Clone this repository:

   ```bash
   git clone https://github.com/shankarcmalnayak20-ops/theater-booking-system.git
   ```

2. Open the `TheatreTicketBookingSystem` folder in Eclipse or your Spring Boot IDE.

3. Open `src/main/resources/application.properties` and set your MySQL password:

   ```properties
   spring.datasource.password=CHANGE_ME_TO_YOUR_MYSQL_PASSWORD
   ```

   Replace `CHANGE_ME_TO_YOUR_MYSQL_PASSWORD` with your actual MySQL root password and save the file.

   > **Do not share or commit your real MySQL password.**

4. Update the Maven project: Right-click Project → Maven → Update Project.

5. Make sure the **MySQL80** service is running.

6. Run `TheatreTicketBookingSystemApplication.java` (Right-click → Run As → Java Application).

7. Open Swagger UI in your browser:

   ```text
   http://localhost:8080/swagger-ui/index.html
   ```

### **Port 8080 Already in Use?**

If the application fails to start because port `8080` is occupied, stop the other application using that port and run the project again.

---

## **REST API Endpoints**

Base URL: `http://localhost:8080`

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Endpoint Name</th>
      <th>HTTP Method</th>
      <th>Endpoint URL</th>
      <th>Parameters</th>
      <th>Response</th>
      <th>Status Code</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>BookingCreate</td>
      <td>POST</td>
      <td><code>/api/v1/theatre-bookings</code></td>
      <td>Request Body</td>
      <td>Booking details</td>
      <td>201 Created</td>
    </tr>
    <tr>
      <td>BookingDisplay</td>
      <td>GET</td>
      <td><code>/api/v1/theatre-bookings</code></td>
      <td>None</td>
      <td>List of bookings</td>
      <td>200 OK</td>
    </tr>
    <tr>
      <td>BookingGetById</td>
      <td>GET</td>
      <td><code>/api/v1/theatre-bookings/{id}</code></td>
      <td>ID</td>
      <td>Booking details</td>
      <td>200 OK</td>
    </tr>
    <tr>
      <td>BookingUpdate</td>
      <td>PUT</td>
      <td><code>/api/v1/theatre-bookings/{id}</code></td>
      <td>ID, Request Body</td>
      <td>Updated booking</td>
      <td>200 OK</td>
    </tr>
    <tr>
      <td>BookingCancel</td>
      <td>DELETE</td>
      <td><code>/api/v1/theatre-bookings/{id}</code></td>
      <td>ID</td>
      <td>Void</td>
      <td>204 No Content</td>
    </tr>
    <tr>
      <td>Report: Date</td>
      <td>GET</td>
      <td><code>/api/v1/theatre-bookings/reports/date</code></td>
      <td>showDate</td>
      <td>Report</td>
      <td>200 OK</td>
    </tr>
    <tr>
      <td>Report: Movie</td>
      <td>GET</td>
      <td><code>/api/v1/theatre-bookings/reports/movie</code></td>
      <td>movieName</td>
      <td>Report</td>
      <td>200 OK</td>
    </tr>
    <tr>
      <td>Report: Customer</td>
      <td>GET</td>
      <td><code>/api/v1/theatre-bookings/reports/customer</code></td>
      <td>customerName</td>
      <td>Report</td>
      <td>200 OK</td>
    </tr>
  </tbody>
</table>

### **Sample Report Requests**

```text
GET /api/v1/theatre-bookings/reports/date?showDate=2026-11-20
GET /api/v1/theatre-bookings/reports/movie?movieName=KGF
GET /api/v1/theatre-bookings/reports/customer?customerName=Rahul
```

### **Sample Request Body (Create / Update)**

> Adjust the field names below to match your actual entity/DTO class.

```json
{
  "customerName": "Rahul",
  "movieName": "KGF",
  "showDate": "2026-11-20",
  "showTime": "18:30",
  "seatsBooked": 3
}
```

The `totalAmount` is calculated automatically by the application (3 × 150 = Rs.450).

---

## **Swagger UI**

After starting the application, open:

```text
http://localhost:8080/swagger-ui/index.html
```

Using Swagger UI you can:

- Create a booking
- View all bookings
- View a booking by ID
- Update a booking
- Delete a booking
- Generate date, movie and customer reports

---

## **Project Structure**

> Update this section to match your actual packages and file names.

```text
TheatreTicketBookingSystem
├── src/main/java/.../
│   ├── controller      # REST controllers
│   ├── service         # Business logic
│   ├── repository      # Spring Data JPA repositories
│   ├── model           # Entity classes
│   ├── dto             # Request/response objects
│   ├── exception       # Exception handling
│   └── TheatreTicketBookingSystemApplication.java
├── src/main/resources/
│   └── application.properties
└── pom.xml
```

---

## **Important Notes**

1. Make sure **MySQL80** is running before starting the application.
2. Enter the correct MySQL password in `application.properties`.
3. Never share or push your real MySQL password to GitHub.
4. Use **24-hour time format** such as `18:30`.
5. Use **yyyy-MM-dd** date format such as `2026-11-20`.
6. The default ticket price is **Rs.150 per seat**.
7. The database `theatre_booking_db` is created automatically.
8. Hibernate creates/updates the `TheatreBookings` table.
9. Use Swagger UI to test the REST APIs.
10. If port `8080` is occupied, stop the other application first.

---

## **Screenshots**

### **Output 1**


<img width="1848" height="972" alt="output-1" src="https://github.com/user-attachments/assets/d9861bfc-6f73-4fe5-b102-de9c42972423" />



### **Output 2**

<img width="1898" height="933" alt="output-2" src="https://github.com/user-attachments/assets/9ef78709-2432-44ae-8c44-06a29cbc3b1f" />


### **Output 3**
<img width="1886" height="957" alt="output-3" src="https://github.com/user-attachments/assets/2e205463-0404-430b-978f-19f2b6f56a0a" />


### **Report by Date**
<img width="1875" height="956" alt="report by date" src="https://github.com/user-attachments/assets/32042c39-df88-4448-bdc2-9d561c3b62c8" />


### **Report by Movie**
<img width="1875" height="959" alt="report by movie" src="https://github.com/user-attachments/assets/cf05b4b0-00d6-4224-bafe-930c164e6843" />


### **Report by Customer Name**
<img width="1870" height="955" alt="report by name" src="https://github.com/user-attachments/assets/7eb62941-78cf-4cf3-a0c1-62df37948aeb" />


---## **Live Demo**

**Deployed Website:** https://theater-booking-system-production-f0bc23a3.up.railway.app/




## **Student Details**

| | |
|---|---|
| **Student Name** | SHANKAR H C |
| **USN** | 4AL24CS180 |
| **Project** | Theatre Ticket Booking Management System |
| **Backend** | Spring Boot |
| **Database** | MySQL 8 |
| **Java Version** | Java 21 |
