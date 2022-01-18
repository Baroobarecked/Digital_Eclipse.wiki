# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   - When I'm on the `/signup` page:
      - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      - I would like the website to log me in upon successful completion of the sign-up form.
         - So that I can seamlessly access the site's functionality
   - When I enter invalid data on the sign-up form:
      - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
         - So that I can try again without needing to refill forms I entered valid data into.

### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   - When I'm on the `/login` page:
      - I would like to be able to enter my email and password on a clearly laid out form.
      - I would like the website to log me in upon successful completion of the lob-up form.
         - So that I can seamlessly access the site's functionality
   - When I enter invalid data on the log-up form:
      - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
         - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
   - When I'm on either the `/signup` or `/login` pages:
      - I can click on a Demo User button to log me in and allow me access as a normal user.
         - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   - While on any page of the site:
      - I can log out of my account and be redirected to the login page.
         - So that I can easily log out to keep my information secure.

## Albums

### Create Albums

- As a logged in user, I want to be able to create new albums.
   - When I am on the `/albums` page:
      - I can create a new album with an image.
         - So I can easily access it later on the home page.

### View Albums

- As a logged in user, I want to be able to view albums.
   - When I am on the `/albums` page:
      - I can view albums I have created.
         - So I can interact with them and play music

### Update Albums

- As a logged in user, I want to be able to update albums.
   - When I am on the `/albums` or `/albums/:id` page:
      - I can update an albums information.
         - So it is always correct and accurate.

### Destroy Albums

- As a logged in user, I want to be able to destroy albums.
   - When I am on the `/albums` or `/albums/:id` page:
      - I can delete an album.
         - So when I no longer want it, it will not get in the way.

## Songs

### Create Songs

- As a logged in user, I want to be able to create songs.
   - When I am on the `/albums` or `/albums/:id` page:
      - I can create a new song to add to the album.
         - So that when an album is created I can quickly add content to it.

### View Songs

- As a logged in user, I want to be able to view songs.
   - When I am on the `/albums/:id` page:
      - I can view the songs in an album.
         - To decide if it is the album I want to play.

### Update Songs

- As a logged in user, I want to be able to update songs.
   - When I am on the `/albums/:id` page:
      - I can update the songs in an album.
         - So I can keep the information correct.

### Destroy Songs

- As a logged in user, I want to be able to delete songs.
   - When I am on the `/albums/:id` page:
      - I can delete a song from an album.
         - So if I decide it is no longer needed it can be removed.

## Forums

### Create Forums

- As a logged in user, I want to be able to create forums.
   - When I am on the `/forums` page:
      - I can create a forum.
         - So I can begin a conversation about records that is important to me.

### View Forums

- As a user, I want to be able to view forums.
   - When I am on the `/forums` page:
      - I can view any forum.
         - So the information shared in the community is freely available.

### Update Forums

- As a logged in user, I want to be able to update forums.
   - When I am on the `/forums/:id` page:
      - I can update a forum. 
         - So that it stays relevant to the conversation.

### Destroy Forums

- As a logged in user, I want to be able to delete forums.
   - When I am on the `/forums/:id` page:
      - I can destroy a forum.
         - So that if the conversation becomes offensive to the public eye it can be removed.

## Posts

### Create Posts

- As a logged in user, I want to be able to create posts.
   - When I am on the `/forums/:id` page:
      - I can create a new post inside of a forum.
         - So I can actively take part in the conversation and share my thoughts.

### View Posts

- As a user, I want to be able to view posts.
   - When I am on the `/forums/:id` page:
      - I can view all posts inside of a conversation.
         - So that I may be able to get information without having it to be asked again.

### Update Posts

- As a logged in user, I want to be able to update posts.
   - When I am on the `/forums/:id` page:
      - I can update my posts.
         - So it always accurately portrays my thoughts.

### Destroy Posts

- As a logged in user, I want to be able to delete posts.
   - When I am on the `/forums/:id` page:
      - I can delete my posts.
         - So if it no longer represents my thoughts and opinions it can be removed.
