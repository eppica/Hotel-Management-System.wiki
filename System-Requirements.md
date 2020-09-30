# Functional Requirements

### FR01. The system allows the Owner to register Staff, with the attributes:
- Name
- Access Level (Owner, Staff)
- Login
- Password

### FR02. The system must allow the Owner to register the Room Types of the hotel, with the attributes:
- Name  
- Description  
- Daily price

### FR03. The system must allow the Owner to register the Rooms of the hotel, with the attributes:
- Room Type  
- Number  

### FR04. The system must allow the staff to register Guests, with the attributes:
- Name  
- Document  
- Birth Date  
- E-mail  
- Phone number  

### FR05. The system must allow the staff to book Guests, with the attributes:
- Room  
- Guest
- Arrival  
- Departure
- Total
- Responsible staff

### FR07. The system must keep record of the payment, with the attributes:
- Value
- Method (Cash, Card)
- Date and time of the payment

### FR08. The system must keep record of Guests check-ins, with the attributes:
- Date and time of the check-in
- Responsible staff

### FR09. The system must keep record of Guests check-outs
- Date and time of the check-out
- Responsible staff

### FR10. The system must prevent a Guest to check-out without paying

### FR11. The system must provide reports to Owner

# Non-Functional Requirements

### NFR01. The system must allow Owner to edit and delete Staff

### NFR02. The system must allow Owner to edit and delete Room Type

### NFR03. The system must allow Owner to edit and delete Room

### NFR04. The system must allow Owner to edit and delete Payment

### NFR04. The system must allow the Owner to delete Check-in or Check-out

### NFR05. The system must allow the Staff to edit and delete Guest

### NFR06. The system must allow the Staff to edit and delete Booking