# Functional Requirements

### FR01. The system must allow login for two level of users:
- Owner
- Staff  

### FR02. The system must control the access depending on the user level

### FR03. The system allows the Owner to register Staff, with the attributes:
- Name
- Access Level (Owner, Staff)
- Login
- Password

### FR04. The system must allow the Owner to register the Room Types of the hotel, with the attributes:
- Name  
- Description  
- Daily price

### FR05. The system must allow the Owner to register the Rooms of the hotel, with the attributes:
- Room Type  
- Number  

### FR06. The system must allow the staff to register Guests, with the attributes:
- Name  
- Document  
- Birth Date  
- E-mail  
- Phone number  

### FR07. The system must allow the staff to book Guests, with the attributes:
- Room  
- Room Type
- Guest
- Arrival  
- Departure
- Total
- Responsible staff

### FR08. The system must keep record of the payment, with the attributes:
- Value
- Method (Cash, Card)
- Date and time of the payment

### FR09. The system must keep record of Guests check-ins, with the attributes:
- Date and time of the check-in
- Responsible staff

### FR10. The system must keep record of Guests check-outs
- Date and time of the check-out
- Responsible staff

### FR12. The system must prevent a Guest to check-out without paying

### FR13. The system must provide reports to Owner

# Non-Functional Requirements

### NFR01. The system must allow Owner to edit and delete Staff

### NFR02. The system must allow Owner to edit and delete Room Type

### NFR03. The system must allow Owner to edit and delete Room

### NFR04. The system must allow Owner to edit and delete Payment

### NFR05. The system must allow the Owner to delete Check-in or Check-out

### NFR06. The system must allow the Staff to edit and delete Guest

### NFR07. The system must allow the Staff to edit and delete Booking