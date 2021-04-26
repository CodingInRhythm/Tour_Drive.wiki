# User-facing routes

## /login

### Log in page

This page displays a log in form
* GET /login
* POST /login

## /signup 

### Sign up page

This page displays a signup form.
* GET /signup
* POST /signup

### Home page

This page displays a home/landing page. This page will have a button to the log-in and sign-up pages
* GET /

## User profile page

This page displays user profile page which has ability to edit profile details, view collections, leave comments and view follows

* GET /TourDrive/users/:userId

## Artist page

This page display artist page with collection of albums released and sidebar with artist information and follow button

* GET /TourDrive/artists/:artistid

## Album page

This page displays individual album details as described in album page feature list.  

* GET /TourDrive/albums/:albumId


