# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/register` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

## Tickets
### View Ticket
* As a logged in user, I want to go to `/ticket/ticket-list` to get a list of tickets I can view.
  * When I click on any ticket:
    * I will be sent the ticket's information with everything loaded.
      * So I can view whatever information that is needed.

### Create Ticket
* As a logged in user, I want to be able to create any incoming ticket.
  * When I click on the New Ticket button:
    * I will be sent to the form to create a new ticket.
      * So I can create a new ticket for service.

### Update Ticket
* As a logged in user, I want to be able to update any ticket already in the system.
  * When I click on the Update button:
    * It will check to make sure all input fields are correct.
      * So I will be able to update information without any errors.

### Delete Ticket
* As a logged in user, I want to be able to delete any ticket from the system.
  * When I click on the ticket options menu:
    * I can click "Delete Ticket" to open a confirm delete modal.
      * So I can make sure it wasn't a mistake then remove.

## Parts
### View Part
* As a logged in user and already have a ticket created, I want to view all parts
  * When going to `/parts/part-list`:
    * I can press any part to be sent to the part's information.
      * So I can see the needed information about a part and make changes if needed.
* As a logged in user and already have a ticket created, I want to view any parts the ticket has
  * When going to the ticket's "Service Tracking" information:
    * I will be able to see any parts under the "Part Information" section.
 
### Create Part
* As a logged in user and already have a ticket created, I want to add a part to the ticket.
  * When going to the ticket's "Service Tracking" section:
    * There will be a section for Part Information.
      * So I can enter the part's information in.
    * There will be an add button I can click and it will add a new part block.
      * So I can add the parts information.

### Update Part
* As a logged in user and already have a ticket created, I want to be able to update a part on a ticket.
  * When going to the ticket's "Service Tracking" section:
    * There will be an update button I can click.
      * So I can update the parts information if needed.

### Delete Part
* As a logged in user and already have a ticket created, I want to be able to delete a part on a ticket.
  * When going to the ticket's "Service Tracking" section:
    * There will be a delete button I can click.
      * So I will be able to delete the part off the ticket.

## Claims
### View Claim
* As a logged in user and already, I want to be able to view all the claims submitted.
  * When going to `/claims/claim-list`:
    * You are able to click on a claim to see the claim information.
      * So I will be able to see the claim information and make changes if needed.
* As a logged in user and already have a ticket completed, I want to be able to view the claim for the ticket.
  * When going to the ticket's "Service Tracking" section:
    * There will be a section for "Claim Information"
      * Where it will load any claim information if there is any

### Create Claim
* As a logged in user and already have a ticket completed, I want to be able to create the claim for the ticket.
  * When going to the ticket's "Service Tracking" section:
    * There will be a section for "Claim Information"
      * Inside there will be an "Add" Button I can press to add any information added

### Update Claim
* As a logged in user and already have a ticket completed, I want to be able to update the claim for the ticket.
  * When going to the ticket's "Service Tracking" section:
    * There will be an update button I can click.
      * So I can update the parts information if needed.

### Delete Claim
* As a logged in user and already have a ticket completed, I want to be able to delete the claim for the ticket.
  * When going to the ticket's "Service Tracking" section:
    * There will be a delete button I can click.
      * So I will be able to delete the part off the ticket.