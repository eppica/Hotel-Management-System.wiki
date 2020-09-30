# Use Case Diagram

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/UseCaseDiagram.png" width=900>

# Use Case Descriptions

## Use Case 01: Login
#### User:
Owner, Staff

#### Abstract:
This Use Case begins when the user opens the system. The goal is to allow the system to control the access to the functions of the program.

### Main Flow:

- The user request a page to the system
- The system returns the login page
- The user fills in the login form, with the attributes: 
    - login  
    - password
- The system validates the data


<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/Login.png" width="500">

### Alternative Flow:

- The system does not validate the data and output a error message
- The system request the user to fill the form again
- The user fills in the form

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/AlternativeLogin.png" width="500">

### Post conditions:
- The system create user session
- The system returns Dashboard page, a different one for each user (Owner or Staff)

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/OwnerDashboard.png" width="500">
<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/StaffDashboard.png" width="500">

## Use Case 02: Create Staff

#### User:
Owner

#### Abstract:
This Use Case begins when the user open the New Staff page.

### Main Flow:

- The user fills in the New Staff form, with the attributes: 
    - Name
    - Access Level
    - Login
    - Password

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/NewStaff.png" width="500">

### Post conditions:
- The system saves the Staff in the Database
- The system returns the Staff page

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/Staff.png" width="500">

## Use Case 03: Create Room Type

#### User:
Owner

#### Abstract:
This Use Case begins when the user open the New Room Type page.

### Main Flow:

- The user fills in the New Room Type form, with the attributes: 
    - Name
    - Description 
    - Daily Price

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/NewRoomType.png" width="500">

### Post conditions:
- The system saves the Room Type in the Database
- The system returns the Room Type page

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/RoomType.png" width="500">

## Use Case 04: Create Room 

#### User:
Owner

#### Abstract:
This Use Case begins when the user open the New Room page.

### Main Flow:

- The user fills in the New Room form, with the attributes: 
    - Number
    - Room Type

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/NewRoom.png" width="500">

### Post conditions:
- The system saves the Room in the Database
- The system returns the Room page

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/Room.png" width="500">

## Use Case 05: Create Guest

#### User:
Owner, Staff

#### Abstract:
This Use Case begins when the user open the New Guest page, when a Guest without a record in the system comes to the hotel.

### Main Flow:

- The user fills in the New Guest form, with the attributes: 
    - Name
    - Document
    - Birth date
    - Email
    - Phone number

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/NewGuest.png" width="500">

### Post conditions:
- The system saves the Guest in the Database
- The system returns the Guest page

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/Guest.png" width="500">


## Use Case 06: Booking

#### User:
Owner, Staff

#### Abstract:
This Use Case begins when the user open the New Booking page, when a Guest want to make a reservation.

### Main Flow:

- The user fills in the New Booking form, with the attributes: 
    - Room number
    - Room type
    - Guest
    - Arrival date
    - Departure date
- The system calculates the total and add the staff id to the booking

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/NewBooking.png" width="500">

### Post conditions:
- The system saves the Booking in the Database
- The system returns the Booking page

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/Booking.png" width="500">

## Use Case 07: Check-in

#### User:
Owner, Staff

#### Abstract:
This Use Case begins when the user request a check-in for a booking when a Guest arrives.

### Main Flow:

- The user opens the Check-in confirmation, from the Dashboard page
- The system generate the keys for date and time of Check-in and the session staff

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/CheckInDashboard.png" width="500">

### Alternative Flow:

- The user opens the Check-in confirmation, from the Booking page
- The system generate the keys for date and time of Check-in and the session staff

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/CheckInBooking.png" width="500">

### Post conditions:
- The system saves the Check-in in the Database
- The system returns the Booking page

## Use Case 08: Receive Payment

#### User:
Owner, Staff

#### Abstract:
This Use Case begins when the user open the Payment option, when a Guest wants to pay for his reservation.

### Main Flow:

- The user fills in the Payment form, with the attributes:
      - payment value 
      - payment method (cash, card)
- The system generate the keys for date and time of the payment and the session staff

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/PaymentBooking.png" width="500">

### Post conditions:
- The system saves the Booking in the Database
- The system returns the Booking page

## Use Case 09: Check-out

#### User:
Owner, Staff

#### Abstract:
This Use Case begins when the user request a check-out for a booking when a Guest is leaving.

### Main Flow:

- The system verify and the payment is received for that booking 
- The user opens the Check-out confirmation from Booking page or Dashboard page
- The system generate the keys for date and time of Check-out and the session staff

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/CheckOutBooking.png" width="500">
<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/CheckOutDashboard.png" width="500">

### Alternative Flow:

- The system verify and the payment is not received for that booking 
- The system does not show the Check-out option
- The user receive the payment of that booking

<img src="https://github.com/LBeghini/Hotel-Management-System/blob/master/img/mockup/NoCheckOut.png" width="500">


### Post conditions:
- The system saves the Check-out in the Database
- The system returns the Booking page
