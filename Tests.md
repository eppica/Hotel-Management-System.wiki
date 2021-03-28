## The test method

We chose a method from the Hotel class to build the test cases. The Calculate Situation method evaluates the situation of the hotel based on the percentage of the occupied rooms, difference between check-ins and check-outs, and bookings. 

|     Analysis                 | Rooms situation             | Movement              | Incoming bookings       | 
|  :-------                    | :-----:                     | :-------:             | :-----:                 |
| Overbooked                   | occupied rooms > 0.8        | check-in > check-out  | booking quantity > 0.4  |
| Almost overbooked            | occupied rooms > 0.8        | check-in > check-out  | booking quantity <= 0.4 |
| High risk of overbooking     | occupied rooms > 0.8        | check-in = check-out  | booking quantity > 0.4  |  
| Medium risk of overbooking   | occupied rooms > 0.8        | check-in = check-out  | booking quantity <= 0.4 | 
| Slightly risk of overbooking | occupied rooms > 0.8        | check-in < check-out  | booking quantity > 0.4  | 
| Low risk overbooking         | occupied rooms > 0.8        | check-in < check-out  | booking quantity <= 0.4 |
| Low risk of loss             | 0.4 < occupied rooms <= 0.8 | check-in > check-out  | booking quantity > 0.4  |
| Slightly risk of loss        | 0.4 < occupied rooms <= 0.8 | check-in > check-out  | booking quantity <= 0.4 | 
| Medium risk of loss          | 0.4 < occupied rooms <= 0.8 | check-in = check-out  | booking quantity > 0.4  |
| High risk of loss            | 0.4 < occupied rooms <= 0.8 | check-in = check-out  | booking quantity <= 0.4 |
| Almost loss                  | 0.4 < occupied rooms <= 0.8 | check-in < check-out  | booking quantity > 0.4  |
| Loss                         | 0.4 < occupied rooms <= 0.8 | check-in < check-out  | booking quantity <= 0.4 |
| Low risk of bankrupt         | occupied rooms <= 0.4       | check-in > check-out  | booking quantity > 0.4  |
| Slightly risk of bankrupt    | occupied rooms <= 0.4       | check-in > check-out  | booking quantity <= 0.4 | 
| Medium risk of bankrupt      | occupied rooms <= 0.4       | check-in = check-out  | booking quantity > 0.4  |
| High risk of bankrupt        | occupied rooms <= 0.4       | check-in = check-out  | booking quantity <= 0.4 |
| Almost bankrupt              | occupied rooms <= 0.4       | check-in < check-out  | booking quantity > 0.4  |
| Bankrupt                     | occupied rooms <= 0.4       | check-in < check-out  | booking quantity <= 0.4 |

## Defining the test cases

### Enumerate conditions and command blocks
From the `calculateSituation` method, each command block and condition was enumerated:

```java
    public static String calculateSituation(
            Double occupiedRoomsPercentage,
            Double checkInPercentage,
            Double checkOutPercentage,
            Double bookingQuantity){

        if(occupiedRoomsPercentage>0.80){                            //1
            if(checkInPercentage>checkOutPercentage){                //2
                if(bookingQuantity>0.40){                            //3
                    return "Overbooked";                             //4
                }else{
                    return "Almost overbooked";                      //5
                }

            }else if(checkInPercentage.equals(checkOutPercentage)){  //6
                if(bookingQuantity>0.40){                            //7
                    return "High risk of overbooking";               //8
                }else{
                    return "Medium risk of overbooking";             //9
                }
            }else{
                if(bookingQuantity>0.40){                            //10
                    return "Slightly risk of overbooking";           //11
                }else{
                    return "Low risk of overbooking";                //12
                }
            }

        }else if(occupiedRoomsPercentage>0.40){                      //13
            if(checkInPercentage>checkOutPercentage){                //14
                if(bookingQuantity>0.40){                            //15
                    return "Low risk of loss";                       //16
                }else{
                    return "Slightly risk of loss";                  //17
                }

            }else if(checkInPercentage.equals(checkOutPercentage)){  //18
                if(bookingQuantity>0.40){                            //19
                    return "Medium risk of loss";                    //20
                }else{
                    return "High risk of loss";                      //21
                }
            }else{
                if(bookingQuantity>0.40){                            //22
                    return "Almost loss";                            //23
                }else{
                    return "Loss";                                   //24
                }
            }
        }else{
            if(checkInPercentage>checkOutPercentage){                //25
                if(bookingQuantity>0.40){                            //26
                    return "Low risk of bankrupt";                   //27
                }else{
                    return "Slightly risk of bankrupt";              //28
                }

            }else if(checkInPercentage.equals(checkOutPercentage)){  //29
                if(bookingQuantity>0.40){                            //30
                    return "Medium risk of bankrupt";                //31
                }else{
                    return "High risk of bankrupt";                  //32
                }
            }else{
                if(bookingQuantity>0.40){                            //33
                    return "Almost bankrupt";                        //34
                }else{
                    return "Bankrupt";                               //35
                }
            }
        }                                                            //36
    }
```

### Cyclomatic Complexity Graph
From the enumerations, the cyclomatic complexity graph follows:

<img src="https://github.com/eppica/Hotel-Management-System/blob/master/img/ComplexityGraph.png" width="1500px">

### Determine Test Cases
From the analysis of the Cyclomatic Complexity, the test cases are determined:

|             | Occupied rooms | Check in    |  Check out   | Bookings quantity  | Result                        |
|  :-------:  | :-----:        | :-------:   | :-----:      |:---:               | :-----                        |
| **1**       | 0.81           | 1.0         | 0.0          | 0.41               | Overbooked                    |
| **2**       | 0.81           | 1.0         | 0.0          | 0.40               | Almost overbooked             |
| **3**       | 0.81           | 0.0         | 0.0          | 0.41               | High risk of overbooking      |
| **4**       | 0.81           | 0.0         | 0.0          | 0.40               | Medium risk of overbooking    |
| **5**       | 0.81           | 0.0         | 1.0          | 0.41               | Slightly risk of overbooking  |
| **6**       | 0.81           | 0.0         | 1.0          | 0.40               | Low risk of overbooking       |
| **7**       | 0.80           | 1.0         | 0.0          | 0.41               | Low risk of loss              |
| **8**       | 0.80           | 1.0         | 0.0          | 0.40               | Slightly risk of loss         |
| **9**       | 0.80           | 0.0         | 0.0          | 0.41               | Medium risk of loss           |
| **10**      | 0.80           | 0.0         | 0.0          | 0.40               | High risk of loss             |
| **11**      | 0.80           | 0.0         | 1.0          | 0.41               | Almos Loss                    |
| **12**      | 0.80           | 0.0         | 1.0          | 0.40               | Loss                          |
| **13**      | 0.39           | 1.0         | 0.0          | 0.41               | Low risk of bankrupt          |
| **14**      | 0.39           | 1.0         | 0.0          | 0.40               | Slightly risk of bankrupt     |
| **15**      | 0.39           | 0.0         | 0.0          | 0.41               | Medium risk of bankrupt       |
| **16**      | 0.39           | 0.0         | 0.0          | 0.40               | High risk of bankrupt         |
| **17**      | 0.39           | 0.0         | 1.0          | 0.41               | Almost bankrupt               |
| **18**      | 0.39           | 0.0         | 1.0          | 0.40               | Bankrupt                      |
