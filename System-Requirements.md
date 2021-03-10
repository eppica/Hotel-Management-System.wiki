# Functional Requirements
Here there is a list of the requirements that the system must satisfy.

### FR01: The system must have access control
The system must control the access for two level of users:
- Owner
- Staff  

#### Owner
The Owner is the administrator user, and have access to the whole system, as described in the table:

|                       |               View |            Create |            Update |             Delete |
| -------------         |              :----:|           :------:|            :-----:|             :-----:|
| Room Type             | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
| Room                  | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
| User (Staff or Owner) | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
| Guest                 | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
| Booking               | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
| Payment               | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
| Check-in              | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
| Check-out             | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
  
It can also Generate Reports

#### Staff
The Staff is the basic user, and have limited access to the system, as described in the table:

|                       |               View |            Create |            Update |             Delete |
| -------------         |              :----:|           :------:|            :-----:|             :-----:|
| Room Type             | :heavy_check_mark: |                :x:|               :x: |                :x: |
| Room                  | :heavy_check_mark: |                :x:|               :x: |                :x: |
| User (Staff or Owner) |                :x: |                :x:|                :x:|                :x: |
| Guest                 | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
| Booking               | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
| Payment               | :heavy_check_mark: |:heavy_check_mark: |                :x:|                :x: |
| Check-in              | :heavy_check_mark: |:heavy_check_mark: |                :x:|                :x: |
| Check-out             | :heavy_check_mark: |:heavy_check_mark: |                :x:|                :x: |


### FR02. The system must control the access depending of the user role
When the user types its credentials in the login page, the system must identify the role of the user and redirect its correct dashboard page. 

## General requirements

### FR03. The system allows the Owner to register Staff
The owner inputs the following attributes of the user:
- Name
- Access Level (Owner, Staff)
- Login
- Password

### FR04. The system must allow the Owner to register the Room Types of the hotel
The owner inputs the following attributes of the Room Type:
- Name  
- Description  
- Daily price

### FR05. The system must allow the Owner to register the Rooms of the hotel
The owner inputs the following attributes of the Room:
- Room Type  
- Number  

### FR06. The system must allow users to register Guests
The staff or owner inputs the following attributes of the Guest:
- Name  
- Document  
- Birth Date  
- E-mail  
- Phone number  

### FR07. The system must allow users to book Guests
The staff or owner inputs the following attributes of the Booking:
- Room  
- Room Type
- Guest
- Arrival date
- Departure date
The system must automatically determine the following attributes:
- Total
- Responsible staff

### FR08. The system must keep record of the payment
The staff or owner inputs the following attributes of the Payment:
- Value
- Method (Cash, Card)
- Date and time of the payment

### FR09. The system must keep record of Guests check-ins
The staff or owner inputs the following attributes of the Check-in:
- Date and time of the check-in

### FR10. The system must keep record of Guests check-outs
The staff or owner inputs the following attributes of the Check-out:
- Date and time of the check-out


## Attributes

### FR12. The system must prevent a Guest to check-out without paying
The Guest can pay for the reservation in portions, divided in different moments 

### FR13. The system must provide reports to Owner

# Non-Functional Requirements

### NFR01. The system must allow Owner to edit and delete Staff

### NFR02. The system must allow Owner to edit and delete Room Type

### NFR03. The system must allow Owner to edit and delete Room

### NFR04. The system must allow Owner to edit and delete Payment

### NFR05. The system must allow the Owner to delete Check-in or Check-out

### NFR06. The system must allow the Staff to edit and delete Guest

### NFR07. The system must allow the Staff to edit and delete Booking