# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

  

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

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
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


# Accord

## Servers

### Creating a Server

* As a logged in user, I want to be able to create a server by clicking the ‘Create Server Button’ that will display a modal of options.
  * On the modal view, I can name the server and choose a server icon


### Viewing Server

* As a logged in user, I want to be able to view all the servers I am a member of, and when I click on a server, it will bring me to the server page.
  * When I am on the `/channel/<channelID>`:
    * I want to be directed to the general text channel of the server, or the previous text channel I viewed
    * I can view all the members within the server from the “members” list.
    * I can view all the created channels.


### Updating a Server

* As a server owner, I want to be able to edit my server by clicking on the “Server Settings” button that will bring me to the server settings modal.
  * When I am on the server settings modal:
    * I should be able to change the server’s profile image and name (Roles Permissions are bonus)
    * I can also remove members from the server
  


### Deleting a Server

* As a logged in user and the owner of the server, I can delete a server by clicking on the “Delete” button on the “Server Settings” modal
  * When I am on the "Delete Confirmation" modal:
    * I have the option to cancel or confirm the deletion of the server.
      * If I choose to confirm the
        * I would have to type in the server name to match the EXACT name of the server and then click “Confirm” to delete the server. 
    * After deleting the server, the server will not be in the server list anymore and I will be redirected to the user's view (friends list) page, 
      `/channel/current`.
  * If I click “Cancel”, nothing will happen and the confirmation box will close. 
    * I will still be on the “Server Settings” page.

## Channels Within Servers

### Create a Server Channel

* As a server owner, I want to be able to create a channel by clicking on the “Create Channel” button on the channel tab or in the right click menu.
  * When I am on the "Create Channel" modal:
    * I want to be able to name the channel.
    * I want to be able to choose whether the channel is a voice or text chat.

### Viewing Server Channels

* As a server member, when clicking on a text channel, I am able to see the channel’s message history.
  * When I am on `/channel/<channelID>`:
    * I can view the text channel's content.
    * I can see the user’s profile image, name, and timestamp of the message creation/edit date.

### Edit a Server Channel

* As a server owner, when I right click or hover over a channel, I can click on the “Edit Channel” button that will open the "Channel Settings" 
  modal,
  * When I am on the "Channel Settings" modal:
    * I can change the channel name and description
      * After Editing a channel, I can press the “Save Changes” button or click outside the modal to exit.

### Delete a Server Channel
* As a server owner, when I right click or hover over a channel, I can click on the “Delete Channel” button that will display a "Delete Confirmation" 
  modal.
  * When I am on the "Delete Confirmation" modal:
    * I can click on “Delete Channel” will remove the channel from the channel list and close the modal

## Live Chat

### Create Live Chat

* As a logged in user or server owner, I want to be able to create a live chat by creating a server channel or starting a private chat with another 
  logged in user.

### View Live Chat

*As a logged in user or server member, when a user sends messages privately or in a server channel, I want to be able to view their messages in real 
 time. 

## Direct Messaging

### Create and View Direct Messages

* As a logged in user or server member, I want to be able to send messages in the server channels or to other logged in users directly
  * When I am viewing any live chat on `/channel/<channelID>` `/channel/current/<channelID>`:
    * I can click on the text input field to create and send a message.

### Update and Delete Messages
* As a logged in user and owner of a message, I want to be able to edit or delete my messages when hovering over or right clicking one of my messages:
   * I can have the option to edit or delete my message.
     * When I press the "Delete" button:
       * A "Delete Confirmation" modal will appear when deleting.
     * When I press the "Edit" button:
       * The original message will be displayed in a text input field.
       * A "Save" or "Cancel" button will appear under the text input field.
