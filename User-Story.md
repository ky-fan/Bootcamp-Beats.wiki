# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the /signup page:
    * I would like to be able to enter my email, username, artist name, full name and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the log-in form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-in form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to a page displaying Tracks.
            * So that I can easily log out to keep my information secure.

# Music Player
## Playing Music
* As a registered and unauthorized user I want to be able to play any music track
    * While on any page of the site:
        * If there is a track displayed, I want to be able to play that track
        * I can control what part of the track to play, whether the track is playing or not, the volume, whether or not the track loops.
            * Music will continue to play without user input so long as I do not log in/out

# Tracks
## Creating Tracks
* As a logged in user, I want to be able to post new Tracks.
    * When I'm on the /tracks/new page:
        * I can create and submit a new Track.
            * So that I can share my artistic expression with the world.
## Viewing Tracks
* As a logged in or logged out user, I want to be able to view a selection of Tracks.
    * When I'm on the /tracks page:
        * I can view all of the posted Tracks.
            * So that I can read and interact with the music of the community.
    * When I'm on the /tracks/:track_id page:
        * I can view the details of the associated Track
            * So that I can look into the details of a Track I am interested in.
    * When I'm on the /tracks/user/:user_id page:
        * I can view the posted Tracks by the specified user.
## Updating Tracks
* As a logged in user, I want to be able to edit my Tracks by clicking an Update button associated with the Track.
    * When I'm on the /tracks/:track_id page:
        * I can click "Update" to make permanent changes to Tracks I have posted.
            * So that I can fix any errors I make in my Tracks.
## Deleting Tracks
* As a logged in user, I want to be able to delete my Tracks by clicking a Delete button associated with the Track.
    * When I'm on the /tracks/:track_id page:
        * I can click "Delete" to permanently delete a Track I have posted.
            * So that when I realize I would like a different artistic persona online, I can more easily reflect that.
# Albums
## Creating Albums
* As a logged in user, I want to be able to post new Albums.
    * When I'm on the /album/new page:
        * I can create and submit a new Album.
            * So that I can add tracks and share my music collections with the world.
## Viewing Albums
* As a logged in or logged out user, I want to be able to view a selection of Albums.
    * When I'm on the /albums page:
        * I can view the posted Albums.
            * So that I can see the art of the community.
    * When I'm on the /albums/users/:user_id page:
        * I can view a list of the specified user's posted Albums.
            * So that I can see the specified user's albums in one place.
## Updating Albums
* As a logged in user, I want to be able to edit my Albums by clicking an Edit button associated with the Album on the Album's details page.
    * When I'm on the /albums/:album_id page:
        * I can click "Edit" to make permanent changes to Albums I have posted.
            * So that I can fix any errors I make in my Albums or add additional tracks.
## Deleting Albums
* As a logged in user, I want to be able to delete my Albums by clicking a Delete button associated with the Album on that Album's details page.
    * When I'm on the /albums/:album_id page:
        * I can click "Delete" to permanently delete an Album I have posted.
            * So that when I realize I would like a different artistic persona online, I can more easily reflect that.
# Likes
## Viewing Likes
* As a user, I want to be able to see the number of like a track has.
    * When I'm on the /tracks or /tracks/:trackId page:
        * I can see the number of likes on a track's card.
            * So that I know which tracks are popular.
## Liking/Unliking
* As a logged in user, I want to be able to like and unlike tracks.
    * When I'm on the /tracks or /tracks/:trackId page:
        * I can see my current like status of a track, as well as toggle it by clicking on the status.
            * So that I can see which tracks I've enjoyed in the past at a glance.

# Playlists (All playlist functionality is for future development)
## Creating Playlists
* As a logged in user, I want to be able to post new Playlists.
    * When I'm on the playlists/new page:
        * I can create and submit a new Playlist.
            * So that I can collect tracks for a particular activity or occasion
## Viewing Playlists
* As a logged in user, I want to be able to view my created playlists.
    * When I'm on the /playlists page:
        * I can view my created Playlists.
            * So that I can select a playlist for a particular activity or occasion, or decide to change or delete any should I see fit.
    * When I'm on the /playlists/:playlist_id page:
        * I can view the details of the specified playlist
            * So that I can view and edit the specified playlist
## Updating Playlists
* As a logged in user, I want to be able to edit my Albums by clicking an Edit button associated with the Album anywhere that Album appears.
    * When I'm on the /playlists/:playlist_id page:
        * I can click "Edit" to make permanent changes to Playlists I have posted.
            * So that I can fix any errors I make in my Playlists or add/remove/reorder tracks.
## Deleting Playlists
* As a logged in user, I want to be able to delete my Playlists by clicking a Delete button associated with the Playlist.
    * When I'm on the /playlists/:playlist_id page:
        * I can click "Delete" to permanently delete a Playlist I have posted.
            * So that when I realize I no longer need a playlist, I can remove it from the list.

