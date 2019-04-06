## Responsibility of the Backend Service to:
* Retrieve the Cart Specified
* Generate a Record Locator
    * this way
* Add/Update the Itinerary for that cart (UpsertItinerary Stored Proc for SQL/MySQL and Itineraries collection for Cosmos)
* Delete the Cart (DeleteCart Stored Proc for SQL/MySQL and Carts collection for Cosmos)

## Supported Backend Service transports:

General format of the JSON body that is in the Message:

   `{cartId: "<cart id>", purchasedOn: "<ISO format (ISO 8601) of Date>" }` [Date Format Ref](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString)


1. Monolith:  No transport required, the Web will synchronously persist the Cart as an Itinerary (see Data providers for details) with some kind of simulated delay of up to 5 seconds.
1. Http: REST POST Method:
    1. Full URL is in Key Vault Secret ContosoTravel--ServiceFQDN
    1. Content-Type = application/json
    1. JSON Body as content
1. Service Bus:
    1. ConnectionString is in Key Vault Secret ContosoTravel--ServiceConnectionString
    1. QueueName to queue message to is PurchaseItinerary
    1. JSON Body is the content of the message


     