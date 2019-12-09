# What does the Security Service consist of?
## Security Table (In PostgreSQL database for table security)
* user_id
* email
* password (encrypted string)
* roles (if multiple roles separate using ", " i.e "ADMIN, USER")
## CarDto Bean
* int seatNumber
## HouseLocation Bean
* int locationID
* String address1
* String address2
* String city
* String state
* String zipCode
* String housingLocationName
* TrainingLocation trainingLocation
## Login Bean
* String email
* String password
## RegisterDto Bean
* UserDto userDto
* String password
## Security Bean
* int userID
* String email
* String password
* String roles
## TrainingLocaiton Bean
* int trainingLocationID
* String trainingLocationName
## UserDto Bean
* String email
* String firstName
* String lastName
* String phoneNumber
* String rideStatus
* String role
* boolean accountStatus
* HouseLocaiton houseLocation
* CarDto carDto
## UserPrincipal Bean
* Security security
## Security Repository (Additional Methods)
* Security findByEmail(String email)
## DbInit
* SecurityRepository securityRepository
* PasswordEncoder passwordEncoder
* void Run(String... args) - Runs at the beginning of the Security Service start up. Initializes the database on each startup for testing purposes.
## SecurityService Service
* SecurityRepository securityRepository
* PasswordEncoder passwordEncoder
* Security createUserSecurity(Security security) - Creates user with user role in the security database.
* Security createAdminSecurity(Security security) - Creates user with admin role in the security database.
* Security createNullSecurity(Security security) - Creates user with null role in the security database (For testing). 
## UserPrincipalDetailsService Service
* SecurityRepository securityRepository
* UserDetails loadUserByUsername(String s) - Returns a UserPrincipal object which contains the info for a logged in user.