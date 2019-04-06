## SQL Server and MySQL:
* Airports
    * **GetAllReports()** returns AirportCode, AirportName, State, CityName, TimeZone for all Aiports
    * **FindAirportByCode(AirportCodeP [CHAR] (3))** returns AirportCode, AirportName, State, CityName, TimeZone for specified Airport
* Cars
    * **FindCarById(IdP [int])** returns Id, Location, StartingTime, EndingTime, Cost, CarType for specified Cars
    * **FindCars(LocationP[CHAR] (3), DesiredTimeP [DATETIMEOFFSET])** returns Id, Location, StartingTime, EndingTime, Cost, CarType for found Cars
* Flights
    * **FindFlightById(IdP [int])** returns Id, DepartingFrom, ArrivingAt, DepartureTime, ArrivalTime, Duration, Cost for specified Flight
    * **FindFlights(DepartingFromP[CHAR] (3), ArrivingAtP[CHAR] (3), DesiredTimeP [DATETIMEOFFSET], SecondsOffsetP int)** returns Id, DepartingFrom, ArrivingAt, DepartureTime, ArrivalTime, Duration, Cost for found Flights based on searching for a range that is from (DesiredTimeP - SecondsOffsetP) to (DesiredTimeP + SecondsOffsetP)
* Hotels
    * **FindHotelById(IdP [int])** returns Id, Location, StartingTime, EndingTime, Cost, RoomType for specified Hotels
    * **FindHotels(LocationP [CHAR] (3), DesiredTimeP [DATETIMEOFFSET])** returns Id, Location, StartingTime, EndingTime, Cost, RoomType for found Hotels
* Carts
    * **GetCartById(IdP [varchar] 36/[uniqueidentifer])** returns Id, [DepartingFlight], [ReturningFlight], [CarReservation], [CarReservationDuration], [HotelReservation], [HotelReservationDuration] specified Cart
    * **DeleteCart(IdP [varchar] 36/[uniqueidentifer])** deletes cart
    * **UpsertCartFlights(IdP [varchar] 36/[uniqueidentifer], DepartingFlightP int, ReturningFlightP int)** add/updates flight info for specific cart
    * **UpsertCartCar(IdP [varchar] 36/[uniqueidentifer], CarReservationP int, CarReservationDurationP float)** add/updates car info for specific cart
    * **UpsertCartHotels(IdP [varchar] 36/[uniqueidentifer], HotelReservationP int, HotelReservationDurationP int)** add/updates hotel info for specific cart
* Itineraries
    * **GetItineraryById(IdP [varchar] 36/[uniqueidentifer])** returns Id, [DepartingFlight], [ReturningFlight], [CarReservation], [CarReservationDuration], [HotelReservation], [HotelReservationDuration], [RecordLocator], [PurchasedOn] specified Itinerary
    * **UpsertItinerary(IdP [varchar] 36/[uniqueidentifer], [DepartingFlightP] int, [ReturningFlightP] int, [CarReservationP] int, [CarReservationDurationP] int, [HotelReservationP] int, [HotelReservationDurationP] float, [RecordLocatorP] [varchar] (10), [PurchasedOnP] DateTimeOffset)** - adds/updates an Itinerary