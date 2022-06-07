# User Stories

## Navigation Bar
- As an unauthorized user, I would like to have a Login and Register button.
  - So that I can easily log in or register to the site and start accessing the site's functionality.
- As a logged in user, I would like a button to easily view my orders.
- As a logged in user, I would like a button to easily log out of my account.
- I would like a button to easily take me to the landing page.

## Users


### Sign Up

- As a new user, I want to be able to sign up via a sign up form.
  - When I am on the `/signup` page:
    - I would like to be able to enter an email, username, and password on the clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign up form.
      - I would like the website to redirect me to the splash page, so I can view the various gigs I can order.
      - So that I can access the site's functionality.
  - When I enter invalid data on the sign up form:
    - I would like to be informed of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without having to refill forms I entered valid data into.

### Log In

- As a registered and unauthorized user, I want to be able to log into the website via a log in form.
  - When I am on the `/login` page
    - I would like to be able to enter my email or username and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the log in form.
      - I would like the website to redirect me to the splash page upon logging in.
      - So that I can seamlessly access the site's functionality.
  - When I enter invalid data on the log in form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  - When I am on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and stay on the page I was viewing.
      - So that I can easily log out and keep my information secure.

## Gigs


### Create

- As a logged in user, I want to be able to provide services to other users. 
  - I would like a clearly laid out form to provide details for the service such as description, a photo, a price, expected delivery timeline, and cancellation policy.
- If I enter invalid data on the creation form:
  - I would like the application to inform me of the fields that I entered incorrectly.

### Read

- As a user, regardless of login status, I would like to be able to view all of the gigs that users have created, as well as any relevant information about the gig.

### Update

- As a logged in user, I want to be able to update gigs that I have created.
  - I would like a clearly laid out form to update details for the service such as description, a photo, a price, expected delivery timeline, and cancellation policy.
- If I enter invalid data on the creation form:
  - I would like the application to inform me of the fields that I entered incorrectly.

### Delete

- As a logged in user, I want to be able to delete gigs that I have created.
  - I would like a warning to pop up allowing me to either confirm or cancel the deletion.

## Orders


### Create

- As a logged in user, I would like to be able to place an order on a gig's page.
  - Upon successful placing of the order, I would the order to appear in my Order dropdown.
- If I enter invalid data on the creation form:
  - I would like the application to inform me of the fields that I entered incorrectly.

### Read

- As a logged in user, I would like to be able to view orders I have placed.

### Update

- As a logged in user, I would like to be able to update orders I have placed.
  - This option should only be available to me if it is within the update timeline laid out in the cancellation policy of that gig.
- If I enter invalid data on the creation form:
  - I would like the application to inform me of the fields that I entered incorrectly.

### Delete

- As a logged in user, I would like to be able to cancel orders I have placed.
  - This option should only be available to me if it is within the cancellation timeline laid out in the cancellation policy of that gig.
  - I would like a warning to pop up allowing me to either confirm or cancel the cancellation.

## Gig Pages


### Display

- As a user, regardless of whether or not I am logged in, I would like to be able to view information about the gig.
  - Information I would like displayed includes: Title, Picture, Provider's Name, Description, Category, Price, Cancellation Policy, Delivery Timeline, Queue

### User Interaction

- As a logged in user, I would like to be able to interact with the gig.
  - I would like to be able to place an order for the service.

## Landing Page


### Display

- As a user, regardless of log in status, I would like to be able to see a sampling of gigs that have been created by users in the different categories.