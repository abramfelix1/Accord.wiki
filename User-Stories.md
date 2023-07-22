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
  * When I am on the server page:
    * I want to be directed to the general text channel, or the previous text channel I viewed
    * I can view all the members within the server from the “members” list.
    * I can view all the created channels.


### Updating a Server

* As a server owner, I want to be able to edit my server by clicking on the “Server Settings” button that will bring me to the server settings page.
  * On the edit page, I should be able to change the server’s profile image and name (Roles Permissions are bonus)
  * I can also remove members from the server
  


### Deleting a Server

* As a logged in user and the owner of the server, I can delete a server by clicking on the “Delete” button on the “Server Settings” page
  * After I click the delete button, it will prompt a confirmation box to delete a server.
  * I would have to type in the server name to match the EXACT name of the server and then click “Confirm” to delete the server. 
    * After deleting the server, the server will not be in the server list anymore and I will be redirected to the friends list page.
  * If I click “Cancel”, nothing will happen and the confirmation box will close. 
    * I will still be on the “Server Settings” page.

## Channels Within Servers

### Create a Server Channel

* As a server owner, I want to be able to create a channel by clicking on the “Create Channel” button on the channel tab or in the right click menu.
  * I want to be able to name the channel
  * I want to be able to choose whether the channel is a voice or text chat.

### Viewing Server Channels

* As a server member, when clicking on a text channel, I am able to see the channel’s message history.
  * In the text channel, messages are displayed alongside the user’s profile image, name, and timestamp of the message creation/edit date

* As a server member, when clicking on the voice channel, I can join the channel and see a list of members in the voice chat.
  * When I click on the voice channel, I am able to join and see my name and profile image in the list of users in the channel.

### Edit a Server Channel

* As a server owner, when I right click or hover over a channel, I can click on the “Edit Channel” button that will bring me to the channel settings page,
  * On the channel settings page, I can change the channel Name and Description
  * After Editing a channel, I can press the “Escape button” to leave the page


### Delete a Server Channel
* As a server owner, when I right click or hover over a channel, I can click on the “Delete Channel” button that will display a confirmation modal.
  * Clicking “Delete Channel” will remove the channel from the channel list and close the modal

## Live Chat

### Create Live Chat

* As a logged in user or server member, I want to be able to view other user’s messages sent, edited, and deleted in real time.

* As a logged in user or server member, I want to be able to communicate through voice chat by pressing a “Call” button or joining a voice channel in a server.

### View Live Chat

*As a logged in user or server member, when a user sends messages privately or in a server channel, I want to be able to view their messages in realtime. 

* As a logged in user or server member, I want to be able to communicate through voice chat by pressing a “Call” button or joining a voice channel in a server. 

### Update Live Chat

* As a logged in user or server member, when I hover over  or right click my message, I can edit my message by pressing the “Edit Message” button.
  * When in Edit mode, my original message is displayed in the textbox, where I can easily make changes to it. 
  * I am able to save or cancel the changes by pressing the respective buttons.

### Deleting Live Chat

* As a logged in user or server member, when I hover over or right click my message, I can delete my message by pressing the “Delete Message” button.
  * Pressing the button will open up a confirmation box to either delete or cancel the action.

* As a logged in user, I can leave a voice chat by pressing the “Disconnect” button.

## Direct Messaging

### Create and View Direct Messages

* As a logged in user or server member, I want to be able to start conversations with other members and friends.
  * On the server member list, if I right click on a user, I can click on the “Message” button to start a conversation.

  * On my friends list, I can click on a friend to start a conversation.
