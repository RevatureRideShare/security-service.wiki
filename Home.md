# Security Table (In PostgreSQL database for table security)
* user_id
* email
* password (encrypted string)
* roles (if multiple roles separate using ", " i.e "ADMIN, USER")
# CarDto Bean
* int seatNumber
# HouseLocation Bean
* int locationID
* String address1
* String address2
* String city
* String state
* String zipCode
* String housingLocationName
* TrainingLocation trainingLocation
# Login Bean
* String email
* String password
# RegisterDto Bean
* UserDto userDto
* String password
# Security Bean
* int userID
* String email
* String password
* String roles
# TrainingLocaiton Bean
* int trainingLocationID
* String trainingLocationName
# UserDto Bean
* String email
* String firstName
* String lastName
* String phoneNumber
* String rideStatus
* String role
* boolean accountStatus
* HouseLocaiton houseLocation
* CarDto carDto
# UserPrincipal Bean
* Security security
