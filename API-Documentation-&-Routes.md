# Frontend Routes
* Sign Up: /signup
* Log in: /login

## Itineraries
* Travel itineraries list: /itineraries
* Travel itineraries detail: /itineraries/:itinerariesId

## Itineraries Manage
* View my own itineraries: /itineraries/current
* Create new itinerary: /itineraries/new "POST"
* Edit itinerary: /itineraries/:itinerariesId/edit "PUT"
* Delete itinerary: /itineraries/:itinerariesId/delete "DELETE"

## Favorites Manage
* View my own favorites: /favorites/current


# Backend Routes
*** All routes will be prefixed with /api ***

## User
* Get current User: /session "GET"
* Login: /session "POST"
* Sign up: /user "POST"

## Itinerary
* Get all itineraries: /itineraries "GET"
* Get all itineraries of current user: /itineraries/current "GET"
* Get itinerary by itinerary Id: /itineraries/:itinerariesId "GET"
* Add image to itinerary based on itinerary Id: /itineraries/:itinerariesId/images "POST"
* Edit itinerary: /itineraries/:itinerariesId "PUT"
* Delete itinerary: /itineraries/:itinerariesId "DELETE"

## Review
* Get all reviews by itinerary Id: /itineraries/:itinerariesId/reviews "GET"
* Create a review: /itineraries/:itinerariesId/reviews "POST"
* Edit a review: /reviews/:reviewId "PUT"
* Delete a review: /reviews/:reviewId "DELETE"

## Favorites
* Get favs of current user: /favorites/current "GET"
* Add fav: /favorites "POST"
* Delete fav: /favorites/:favoriteId "DELETE"

## Images
* Edit itinerary image: /itinerary-image/:imageId "PUT"
* Delete itinerary image: /itinerary-image/:imageId "DELETE"
