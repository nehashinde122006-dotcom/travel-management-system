Acceptance Criteria
US-01: Customer Registration
Given the customer is on the registration page
When valid details are entered
Then the system should create a new customer account.

US-02: Customer Login
Given the customer has a registered account
When correct login details are entered
Then the customer should be logged in successfully.

US-03: View Travel Packages
Given the customer is logged in
When the travel packages page is opened
Then available travel packages should be displayed.

US-04: Book a Travel Package
Given the customer is logged in
When the customer selects and books a travel package
Then the booking request should be submitted successfully.

US-05: View Booking Status
Given the customer has booked a travel package
When the customer opens booking status
Then the current booking status should be displayed.

US-06: Manage Travel Packages
Given the administrator is logged in
When valid travel package details are submitted
Then the travel package should be added or updated in the system.

US-07: Manage Bookings
Given a customer has submitted a booking request
When the administrator approves or rejects the booking
Then the booking status should change accordingly.

US-08: View Booking Reports
Given the management user is logged in
When the management user opens booking reports
Then travel package-wise booking details should be displayed.
