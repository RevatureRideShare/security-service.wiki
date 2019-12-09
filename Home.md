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
## Security Controller (Contains every end point for the entire ecosystem)
* GET ("test/public") - String testPublic()
* GET ("test/user") - String testUser()
* GET ("test/admin") - String testAdmin()
* POST ("/security") - ResponseEntity<?> createSecurity(@RequestBody Security security) 
* GET ("/actuator/hystrix.stream") - String getHystrix() 
* DELETE ("/user/*") - String deleteUser()
* POST ("/admin") - ResponseEntity<?> createAdmin(@RequestBody RegisterDto registerDto) 
* GET ("/admin") - String getAllAdmins() 
* POST ("/user") - ResponseEntity<?> createUser(@RequestBody RegisterDto registerDto) 
* PUT ("/user/{email}") - String updateUser() 
* PATCH ("/user/*") - String patchUser()
* GET ("/user?role={role}") - String getUsersByRole() 
* GET ("/user") - String getAllUsers() 
* GET ("/user/{email}") - String getUserByEmail() 
* POST ("/car") - String createCar() 
* GET ("/user/{email}/car") - String getCarsByUser() 
* POST ("/housing-location") - String createHousingLocation() 
* GET ("/housing-location") - String getAllHousingLocations() 
* GET ("/housing-location/{training-location}/housing-location") - String getHousingLocationsByTrainingLocation() 
* POST ("/training-location") - String createTrainingLocation() 
* GET ("/training-location") - String getAllTrainingLocations() 
## JwtAuthenticationFilter **(THERE ARE SYSTEM ENVIRONMENT VARIABLES IN THIS CLASS THAT WILL NEED TO BE FIXED TO ACTUALLY WORK, RIGHT NOW THEY ARE HARD CODED BECAUSE SPRING SECURITY HANDLES AuthenticationManager IN THE BACKGROUND)**
* To fix the system environment variables @Component should be added to the class and then the issues should be debugged from there.
* This class handles login and registration.
* Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response) - Handles authentication attempts.
* void successfulAuthentication(HttpServletRequest request, HttpServletResponse response, FilterChain chain, Authentication authResult) - Handles the JWT upon successful authentication.
## JwtAuthorizationFilter
* This class handles method level authorization.
* void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain) - This method filters incoming requests and rejects them if the requestor does not have the correct JWT.
* Authentication getEmailPasswordAuthentication(HttpServletRequest request) - This method checks the JWT to see if it is correct.
## JwtProperties
* This class contains the necessary parts to build the JWT.
* String SECRET - Secret string used to ensure JWT came from this service.
* int EXPIRATION_TIME - Time in miliseconds the JWT takes to expire.
* String TOKEN_PREFIX - Plain text prefix prepended to the JWT.
* String HEADER_STRING - Key in the key value pair attached to the header of requests.
## SecurityConfiguration
* void configure(AuthenticationManagerBuilder auth) - **Probably involved in the environmental variable issue mentioned above.**
* void configure(HttpSecurity http) - Defines what roles can access what endpoints.
* DaoAuthenticationProvider authenticationProvider() - Provides the PasswordEncoder and UserDetailsService during startup.

