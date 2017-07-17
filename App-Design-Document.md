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
A platform where students can directly buy/rent/sell books to other local students for low prices. 

#### Audience
College and high school students: many students do not have a lot of free time nor a lot of cash. They will use this app when they need to buy new textbooks but can't afford the high costs.

#### Experience
Users will create an account, which you can log into using FB, google, or an email. As a normal user, I can post book listings when I want to sell/rent a book. Sellers/Renters can set their price and buyers can respond. There will be a private messaging feature for further negotiation. Sellers will be encouraged to keep their prices low and attractive to buyers, and buyers will get secondhand books for a much cheaper price than the university sells them at. Money will not be paid through the app, so students can settle the payments whenever convenient.
Similar apps: eBay, fb's buy/sell groups

[Back to top ^](#)

---

### Technical

#### Screens
* login (connect with fb/google)
* post location
* pick: browse listings, or post a listing
* search + browse listings
* post listing
* view book listing details (popup)
* private messaging screen
* flag/report user

#### External services
* Some messaging API
* some search API
* location API
* Firebase API
* Facebook API

#### Views, View Controllers, and other Classes
* Views
  * loginView (connect with fb/google)
  * locationView: select where you're from
  * transitionView: choose to browse listings, or post a listing
  * listingsView: search + browse listings
  * postListingView: post your own listing
  * listingDetailView: view listing details
  * messageView: private messaging screen
  * flagView: flag/report user
* View Controllers
  * loginView (connect with fb/google)
  * locationView: select where you're from
  * transitionView: choose to browse listings, or post a listing
  * listingsView: search + browse listings
  * postListingView: post your own listing
  * listingDetailView: view details
  * messageView: private messaging screen
* Other Classes
  * User, Listing

#### Data models
* User
  * name
  * email/fb
  * location (coords)
    * school
* Listing
  * title
  * edition
  * author
  * Condition
    * Perfect
    * Like new
    * Good
    * Fair
    * Poor
  * price
  * extra notes

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* lay out UI (paper prototype -> storyboards)
* Implement fb/google login through firebase. 
-* Implement post listings feature.-

#### Week 2
_finishing a usable build_
* Implement textbook search.
* Let users post listings and view details.
* Add a flag/report option which deletes listing after 4 flags.

#### Week 3
* Add a text-messaging API to contact seller
* Implement private messaging or "preferred method of contact".
* Add "rent book" feature, time permitting.

#### Week 4
_starting the polish_
* add book favorites.
* add all art and icons

#### Week 5
_submitting to the App Store_
* Make user interface smoother
* polish all new art and needed icons.

[Back to top ^](#)