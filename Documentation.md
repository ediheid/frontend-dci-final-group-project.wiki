


FRESH BnB!!!!!!!
https://www.istockphoto.com/de/foto/s%C3%BC%C3%9Fe-kleine-terrier-hund-tr%C3%A4gt-sonnenbrille-in-einem-vollen-auto-kofferraum-bereit-gm1271342936-373966383

Software Requirement Specification (SRS)

Introduction

Interactive booking platform for vans and campers including location scouting with an integrated map, messenger, booking system and feed.


Project Scope:

Landing Page view:

Login/sign-up fixed header
Main content - On landing page, 3 randomly generated top properties - And also categories Lake, mountains, beach etc. 
Search function - maybe in header - Once destination is entered into search field the user will be redirected to a map showing pinned available properties - area showing property cards with picture and description - click to view more
Ability to read reviews and view property photos and info of surrounding area without having an account


Login/Sign up

Sign up redirects to a sign up form 
Login redirects to the dashboard
Sign up authorisation email - confirmation
After sign up, user is redirected to login


Dashboard View: 

Successful login directs the user to the dashboard view
Simple to navigate between guest or host content - Use case example from Kathi about the difficulty with AirBnb navigation 


Messages/inbox section



Dashboard Bonus features / idea for dashboard
Favourites section - with a heart to save all favourited hosts or properties
Update user settings
delete user



Guest View
Once clicked users will be redirected to guest view and can interact fully with bookings 
Easy interaction and usability
Geolocation - where is the user? 
Search area with calendar for dates input, location input
Map with available properties pinned
Once pin is clicked user will see the basic property card with ‘see more’ 
List view - saved locations for booking
Browse properties ‘see all in area’ - with card and basic info
‘Your bookings’ - past and future stays



Bonus Guest functionalities
Filter options for utilities such as ‘wifi’, ‘shower’ , ‘cooking area’ - search by price, keywords from hosts description.  
Last minute booking feature for deals
Top locations
Saved locations for future trips
Payment methods - PayPal/credit card
Nearby Features




Host View

Once clicked users will be redirected to host view and can interact with host settings e.g. - putting up properties
Bookings - past and upcoming stays - check in/check out dates
Calendar overview - when hosts property is available
List with all booking requests - easy to use with a simple button function - (maybe sends an auto generated confirmation)
‘Add a new property’ - upload image feature and add property information feature e.g. price/utilities check in/out times/ name of residence / close by entertainment etc.
‘My properties’ - Overview of host’s properties 


Bonus Guest functionalities
Long term stays, special offers


Messaging System
Integrated message/chat 
Users can communicate


Technologies:

App will be built with MERN stack

Possible Integrated Libraries:

Messaging Technology: Socket.io
Useful links: 
https://www.youtube.com/watch?v=tBr-PybP_9c

Calendar Technology: 
https://computer.howstuffworks.com/internet/basics/google-calendar.htm 
https://www.cronofy.com/developers
https://developers.google.com/calendar
https://demo.mobiscroll.com/react/calendar/appointment-booking#


Useful links: https://www.youtube.com/watch?v=m9OSBJaQTlM

Chat platforms:
https://medevel.com/12-open-source-chat-and-messaging-development-sdk-and-frameworks/

Payment Technology:
Stripe

Useful links:
https://www.youtube.com/watch?v=mI_-1tbIXQI
https://www.youtube.com/watch?v=1r-F3FIONl8

Maps Technology:
https://www.here.com/platform/map-data

Useful links:
https://developers.google.com/maps?hl=de

Booking Technology:

Useful links:
https://www.youtube.com/watch?v=70JwyYSosX0&t=32s
https://www.youtube.com/watch?v=YXiIIbg89Ws



Content/ Upload Technology: 
 https://www.contentful.com/developers/docs/extensibility/ui-extensions/
https://openbase.com/categories/js/best-react-file-uploader-libraries



React Packages for notifications, animations etc. More info in styling section



Overall Description

Because of the pandemic more people are traveling within their own countries and camper sales have gone through the roof! Socially distanced holidays are on the rise and of great importance to people from all demographics. 

Since wild camping is not permitted in most European countries our vision is to build an easy to use and accessible, interactive booking platform for vans and campers including location scouting with an integrated map, messenger/chat app, booking system and active community that allows people to legally ‘wild camp’! 

Users can book, plan and find plots and properties where they can set up their campers! 
Hosts can offer private properties where campers can stay and plan bookings via an integrated booking system. 





Customers

App is predominantly for the German market with scalability possibilities across Europe and eventually worldwide.

Anyone who wants to travel with a camper van either on their own, with a family, local honeymoon, retirement holiday - basically anyone  who wants the adventure, thrill and comfort of the camper life! 


Functionality

Easy and straightforward user/login for hosts and guests - easy for user to switch between host and guest profiles
Integrated map with search field and pins of close by accommodation. 
Integrated and easy to use booking system
Local messenger/chat app

Bonus functionality 

Forum/feed based on area with user recommendations, questions, last minute favours - anything that users want to discuss that is related to the area or campers.
Rent a camper function

Platform

Client side Application will be developed in React - with a mobile first and responsive approach
Client side will connect to REST APIs via Node/Express and database built MongoDB allowing easy data retrieval 
Authentication and security with JSON web tokens and Bcrypt
Possibility for Google password integrated with JWT
OATH


Development Responsibilities

The developers on the team will be responsible for writing all the code for the application and developing the database.

Personal Strengths - We can use this to help assign tasks

Edith:
Frontend
Developing from wireframe design into fully responsive and accurate to wireframe design - (building code to look like a given design)
Scss - variables, mixins, queries, reset etc
App and folder structure on frontend
Responsiveness - mobile first approach
UX elements and design, hovers, animations, interactivity steady flow etc
Adding and implementing packages and extra functionality
Accessibility
Comfortable but not confident with some basic backend functionality - sending and receiving requests - email setup

Jan:
JavaScript logic
App structure and functionalities
bacḱend setup
connection between front- and backend
research built in assets to use
building up functionality 
generalist

Marc:
Not my strength for sure to list my strength
I like backend because is very much to do with JavaScript that is my strength but I realised in the last project that is difficult to work in both fields separately 
I have gràfic design skills, but not as good as kathi :) 
I work long time in marketing if this might help in anyway 
I enjoy react a lot
My biggest strengths is flexibility I am open to do whatever I am assigned to do, I motivate myself with anything, so give me the boring stuff if needed

Giuseppe:

​​Proficient understanding of client-side scripting and JS frameworks
Understanding of server-side CSS pre-processing platform such as Tailwind, Bootstrap, SASS
Proficient understanding of async request handling, partial page updates, and AJAX
Knowledge of image authoring tools. Familiarity with tools such as Photoshop, Gimp, Canva
Experience with React
Proficient understanding of cross-browser compatibility issues and ways to work around them
Experience with system architecture
UX/UI 

Kathi:
Structured and organized
Creative
Frontend
HTML/CSS/SASS
React SCSS, working with modals, adding a clean structure for styling
UX/UI
Figma
Designstuff like InDesign (Layout), Illustrator (Vector/Graphics), Photoshop
copying code ;) 
Login - cross server/client functionality - confirmation mail


User Class and Characteristics

Host - Adding properties, accepting bookings, communication with guests, payment capabilities

Guest - Booking available properties, communication with host and other users, 

System Features

Functional Requirements

Upon webpage opening, user can easily search and browse properties
Simple navigation to login / sign up
Once logged in - User will experience an easy booking process
Once logged in users can interact / book / host and communicate via a messaging platform 

Main features include search area, with map and search field
Geolocation
Clickable pins for available properties
Browse properties/ features nearby
Ability to read reviews and view property photos and info / surrounding area without having an account

login/sign-up fixed header
Sign up redirects to a sign up form view 
Login redirects to the dashboard
User Interfaces

Front-end software: ReactJS and SCSS + React add on libraries
Back-end: Node, Express
Database: MongoDB, Cloudinary or similar





















Server side of the final group project for one year intensive web development training at the Digital Career Institute.
Project owners @katharinadobiosch @JanHapple @lopez-marc @giuseppefalcidia and myself @ediheid

Frontend

Things we still need to plan for next week:

Impressum?!

Decide what platforms to use
fonts
Final decision on colour palette
Decide which main libraries we want to use
Clear Design guideline - how we will build, what 


NPM package libraries
loader
AOS
Page transitions
Toast messages



Folder Structure:






Link to Google Doc of design ideas and mood board:
https://docs.google.com/document/d/1iX8J4-3h_hjr_duUmynooQnVK5lXkDLREpAwCNTHAJc/edit?usp=sharing



Link to stylish and free stock images:
https://www.pexels.com/search/campervan/

Link to Pinterest mood board:
https://www.pinterest.de/ediplex/camper-app-inspiration/




Mobile v wireframe:
https://www.figma.com/file/x11XodGB4MEmTNJh1OEM6H/Camping-App?node-id=0%3A1
MVP

Core functionalities: User/login, booking, location and wish lists so we can fully focus on them before moving on to the bonus functionalities
Placeholder elements, design and hard coding of bonus functionalities

Landing page
Search Area
Location / Geolocation
User/login
Dashboard
Guest profile
Host profile
Booking 
Wishlist
Logout

Extra Features

Bonus functionalities: Messaging, payment and notifications 

Create placeholder design elements where we could potentially build bonus functionalities - If we do not manage to build the functionalities in time we can hard code them to present how they will work in the future. 

https://www.gatsbyjs.com/how-it-works/






Edith Todo today : Set up variable and mixins - finalise colour palette - steal colour palette
Roadmap
FLEX!
About Navbar and Search, I did good experience with a height of 8-10vh on mobile devices and a min-padding left and right: 10vw

WEEK I (4 DAYS)

Jan:

Marc:

Kathi:

Giuseppe:

Edith: 

Frontend:
Setup:
Views - individual view folders containing Components, styling of that particular ‘view’ 
App structure and setup of client side
Styling folder - containing overall styling, variable etc - styling modals
React Routing setup
SASS setup - Variables (Colour palette, fonts, main sizing), Mixins(@media queries, reusable styles etc), Reset(Overall body reset) - connections to main Sass
Font downloads
Library setup
Setup ‘Services’ folder for REST apis
Tasks
Navbar - G
Footer - 
Landing Page - K
Login/sign up functionality - K
Basic elements and Components with React logic for connections with backend - REST apis, clickable components ready to connect -E
Search bar - E


Reusable Components 
- Navigation
- Toggle
- Footer
- Buttons
- Cards
- User Images


     
 Backend:
App structure and setup of server side
Build up basic server functions and REST api methods 
Connect backend to MongoDB
Build up models 
Build up routes / controllers/ 
Building REFS between models
Connect to front end

Research 
Cronofy
Google Maps API
Calendar
https://demo.mobiscroll.com/react/calendar/appointment-booking#


User Stories Week 1

// AS A...
// I WANT...
// IN ORDER TO…

NavBar

As a mobile user, I want an easy to use menu/navigation down the bottom of the screen in order to navigate through the site with ease
Before I login - the navbar will only display a login icon 
Navbar will change depending on login/out state 
Maybe …. and guest/host?
Upon login the Navbar will display the following icons: campervan, magnifying glass, heart, speech bubble, profile

           As a tablet and desktop user 
NavBar should be displayed on top
large elements/buttons 
Similar design to mobile version but enlarged 


Footer
As a mobile user we won’t have a footer in order to keep it uncluttered  but keep the information in the profile section down the bottom

As a tablet and desktop user I would like a simple, minimal footer, user friendly including:
copyright
Data Policy
Terms and conditions
Impressum 
Social media links


Landing Page
As mobile, tablet and desktop users we want a clean friendly welcome  in order to see what is available on the site with 3 cards
Cards will be images:
About Us
‘Our favourite places in Schwarzwald’ - click through carousel with some inspirational images
Guest
Host



    
Login/Sign Up

As mobile, tablet and desktop users we want to be able to click on the icon/avatar in the footer/header that will open a ‘sign up’ view with a large avatar and a sign up form - with an option below to ‘log in’ which will redirect to the ‘log in’ view 








Search Bar

             As a  mobile, tablet and desktop user, I want a minimal and intuitive search function at         the top of the page that will expand when tapped or ‘active’ to display all search input fields - dates - check in and check out, how many campers?, filter option/icon that will include predefined options
Includes a question placeholder “Do you dream of Schwarzwald?” 
Search field will have a magnifying glass on the right to 


WEEK II (4 DAYS)

Frontend:

         Backend:

WEEK III (4 DAYS)

Frontend:

         Backend:

WEEK IV (4 DAYS)

Final Version! 

Frontend:

         Backend:




EXTRA FEATURES (4 DAYS)

Payment
https://stripe.com/de?utm_campaign=paid_brand-DE_de_Search_Brand_Stripe-922311349&utm_medium=cpc&utm_source=google&ad_content=301948998218&utm_term=kwd-356366779156&utm_matchtype=b&utm_adposition=&utm_device=c&gclid=Cj0KCQiAzMGNBhCyARIsANpUkzNXyNyzFoZ98MVSlzC-D_fLfHCvxskIrN4XEXifu6hHbOpOBHO10_YaAtrzEALw_wcB






COLLECTION OF USEFUL LINKS

Get started with the Google Maps JavaScript API. View a simple example, learn the concepts, and create custom maps for your site. 
https://developers.google.com/maps/documentation/javascript/overview?hl=de


React, booking system
https://demo.mobiscroll.com/react/calendar/appointment-booking#


Ideas of how to build a booking system:
https://awesomeopensource.com/projects/booking/javascript


Email confirmation 
https://betterprogramming.pub/how-to-create-a-signup-confirmation-email-with-node-js-c2fea602872a

https://blog.bitsrc.io/email-confirmation-with-react-257e5d9de725









