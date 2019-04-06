ContosoTravel Web implementation

## Web Pages (assumption there is a Cart ID in a cookie)
1. GET - **/ or /flights**:  Displays Flight choices
   1. Form posts to /flights/search, collecting:
       1. DepartFrom - Airport Code for departure City
       1. ArriveAt - Airport Code for arriving City
       1. DepartOn - DateTime with Timezone offset for initial flight 
       1. ReturnOn - DateTime with Timezone offset for return flight
1. POST - **/flights/search**: Search Flight choices
   1. Form posts to /flights/purchase, collecting:
       1. SelectedDepartingFlight - Selected ID of Departing Flight
       1. SelectedReturningFlight - Selected ID of Returning Flight
1. POST - **/flights/purchase**: On POST, Add's flight(s) to cart
   1. After adding flight(s) to cart, redirect to /cart
1. GET - **/hotels**:  Displays Hotel choices
   1. Form posts to /hotels/search, collecting:
       1. StartLocation- Airport Code for City
       1. StartDate - Checkin Date
       1. EndDate - Checkout Date
1. POST - **/hotels/search**: Search Hotel choices
   1. Form posts to /hotels/purchase, collecting:
       1. SelectedHotel- Selected ID of Hotel 
       1. NumberOfDays- Number of days (int) staying (calculated from StartDate to EndDate)
1. POST - **/hotels/purchase**: On POST, Add's hotel to cart
   1. After adding hotels to cart, redirect to /cart
1. GET - **/cars**:  Displays Car choices
   1. Form posts to /cars/search, collecting:
       1. StartLocation- Airport Code for City
       1. StartDate - Checkin Date
       1. EndDate - Checkout Date
1. POST - **/cars/search**: Search Car choices
   1. Form posts to /cars/purchase, collecting:
       1. SelectedHotel- Selected ID of Car 
       1. NumberOfDays- Number of days (double) staying (calculated from StartDate to EndDate)
1. POST - **/cars/purchase**: On POST, Add's car to cart
   1. After adding cars to cart, redirect to /cart
1. GET - **/cart**:  Displays full Cart
   1. Form posts to /cart/purchase, sending:
       1. PurchasedOn - DateTime offset of the current date time
1. POST - **/cart/purhcase**: On POST, call the appropriate Purchase Service (Monolith, Http, SerivceBus, EventGrid)
   1. After calling service (either request/response or eventing style), redirect to /itinerary
1. GET - **/itinerary**: Load Itinerary by CartId, if not there, display a message saying its under process
1. GET - **/test**: Randomly generate data used to power Load test
   1. Required Fields (all input with id's and name's the same):
       1. DepartFrom - Airport Code for City
       1. DepartOn - DateTime with Timezone offset for initial flight 
       1. ArriveAt - Airport Code for City
       1. ReturnOn - DateTime with Timezone offset for return flight
       1. PurchasedOn - Randomly generated DateTimeOFfset in the past 30 days