## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---
### App Design

#### Objective
The objective of BobaBeacon is to communicate and connect with other boba enthusiasts, as well as provide new boba places to visit. The app will allow users to find nearby boba stores, help them choose popular drink flavors from the intimidating plethora of flavor combinations each store provides, and allow users to share photos of their favorite boba drinks and places. 

#### Audience
The app is targeting anyone who loves drinking boba, but also anyone who is interested in finding new boba places based on other users’ favorites or reviews.

#### Experience
As a normal user, I want to be able to post photos of my boba so that my friends can see them and post reviews of the places I’ve been to. 
As a power user, I want to be able to wake up everyday and have the app find me a new boba place to go to and then post about the boba I get from there.
We want our app to look like a mix of instagram and yelp, specifically for boba. 

[Back to top ^](#)

---

### Technical

#### Screens
* Map/Search screen -  Shows map of boba places and search bar at top of map, can switch to a list view with search bar at the top
* Post screen - Looks like the screen when you want to upload a photo to Instagram. You first tag the location (from list of our bobaPlaces from database). You can choose to write a review, recommendation, or upload a pic (or all three).
* Feed screen (Boba Bubble) - shows you a feed of pictures, reviews, recommendations of boba from all the posts/bobaPlaces users have gone to (similar to the feed page on instagram).
* Profile screen - feed of all pics, reviews, recommendations a user has made


#### External services
*  Boba Places Database, Google Maps API (if we decide to have a map), Firebase, CocoaPods, Eureka?

#### Views, View Controllers, and other Classes
* MapViewController
  * MapView: map with pins on each boba place with a search bar at the top
  * ListView: list of all boba places with a search bar at the top
  * PlaceView: boba place + its address (not in MVP: feed of all its reviews, recommendations, photos)
* PostViewController
  * PostView: bobaPlace search bar to tag a place, add review, recommendation, photo (don't have to add all three)
* FeedViewController
  * FeedView: feed of all reviews, recommendations, photos of all users
* ProfileViewController
  * ProfileView: all reviews, recommendations, photos of the user
  * SettingsView: change username, log out

#### Data models
* Firebase

[Back to top ^](#)

---

### MVP Milestones
The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!

#### Week 1, 2, 3, 4
* tutorials: individual app

#### Week 5
* use Firebase to create login 
* create the tab bar controller
* make mapView with all boba places (Google Maps API), work on search feature
* begin integrating profile/feed feature (similar to what we did in makestagram)

#### Week 6
* finish integrating feed feature
* finish integrating profile (settings, feed, settings)
* postView to upload photos and post photos/recommendations/reviews

#### Week 7
* finish map/list and search
* finish postView

#### Week 8 
* work on app icons, making the tag names, and the details (screenshots), description
* work on UI design (making photos in photoshop), make icons for the tab bar



[Back to top ^](#)
