## Users
### Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /signup page:
> - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
> - I would like the website to log me in upon successful completion of the sign-up form. So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
> - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). So that I can try again without needing to refill forms I entered valid data into.
### Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the /login page:
> - I would like to be able to enter my email and password on a clearly laid out form.
> - I would like the website to log me in upon successful completion of the lob-up form. So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
> - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). So that I can try again without needing to refill forms I entered valid data into.
### Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the /signup or /login pages:
> - I can click on a Demo User button to log me in and allow me access as a normal user. So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
> - I can log out of my account and be redirected to a page displaying recent FauxTweets. So that I can easily log out to keep my information secure.


***

*** For MVP ***

# 1. Itineraries

## Create Travel Itineraries
As a logged-in user, I want to be able to create new travel itineraries.
* When I'm on the /itineraries/new page:
> - I can write and submit a new itinerary.
> - So that I can share my travel plans with others.

## View Travel Itineraries
As a logged-in or logged-out user, I want to be able to view a list of travel itineraries.
* When I'm on the /itineraries page:
> - I can view a list of itineraries created by users.
> - So that I can explore travel ideas and get inspiration.

## Edit Travel Itineraries
As a logged-in user, I want to be able to edit my travel itineraries.
* When I'm on the /itineraries/current page:
> - I can click "Edit" to make changes to my itineraries.
> - So that I can update my travel plans.

## Delete Travel Itineraries
As a logged-in user, I want to be able to delete my travel itineraries.
* When I'm on the /itineraries/current page:
> - I can click "Delete" to remove an itinerary I posted.
> - So that I can remove outdated or unwanted itineraries.


# 2. Activities (nested under itinerary)

## Create Daily Activities
As a logged-in user, I want to be able to create daily activities.
* When I'm on the /itineraries/:itineraryId activities new page:
> - I can write and submit a new activity.

## View Daily Activities
As a logged-in or logged-out user, I want to be able to view a list of daily activities.
* When I'm on the /itineraries/:itineraryId page:
> - I can view a list of activities created by users.

## Edit Daily Activities
As a logged-in user, I want to be able to edit my daily activities.
* When I'm on the /itineraries/:itineraryId page:
> - I can click "Edit" to make changes to my activities.

## Delete Daily Activities
As a logged-in user, I want to be able to delete my daily activities.
* When I'm on the /itineraries/:itineraryId page:
> - I can click "Delete" to remove an activity I posted.


***

*** For Green-lit ***

# 3. Comments

## Create Comments
As a logged-in user, I want to post new comments on itineraries.
* When I'm on the /itineraries/itineraryId page:
> - I can write and submit a comment on a travel itinerary.
> - So that I can share my thoughts and feedback on the itinerary.

## View Comments
As a logged-in or logged-out user, I want to view comments on a travel itinerary.
* When I'm on the /itineraries/itineraryId page:
> - I can read the comments posted by other users.
> - So that I can see what others think about the itinerary.

## Edit Comments
As a logged-in user, I want to edit my comments on travel itineraries.
* When I'm on the /itineraries/itineraryId page:
> - I can click "Edit" to make changes to my comments.
> - So that I can correct or update my feedback.

## Delete Comments
As a logged-in user, I want to delete my comments on travel itineraries.
* When I'm on the /itineraries/itineraryId page:
> - I can click "Delete" to remove a comment I posted.
> - So that I can retract my feedback if necessary.


# 4. Collections

## Add to Collection
As a logged-in user, I want to add itineraries to my collection.
* When I'm on the /itineraries/itineraryId page:
> - I can click a "Add to Collection" button to save the itinerary to my collection list.

## View Collection
As a logged-in user, I want to see my collection.
* When I'm on the /collections/current page:
> - I can view all the itineraries in my collection list.
> - So that I can easily access itineraries I like.

## Remove from Collection
* When I'm on the /collections/current page:
> - I can click a "Remove" button to delete the itinerary from my collection list.
