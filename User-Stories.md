# Users

## Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
	- When I'm on the `/signup` page: (has multiple sections in the modal)
		- I would like to be able to enter my email, gamertag, first name, preferred password, gender, age, region, playing style, select if I have a mic, and platforms(ex: console or pc), and profile picture on a clearly laid out form.
		- I would like the website to log me in upon successful completion of the sign-up form.
- So that I can seamlessly access the site's functionality

	- When I enter invalid data on the sign-up form:
		- I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
- So that I can try again without needing to refill forms I entered valid data into.

## Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
	- When I'm on the `/login` page:
		- I would like to be able to enter my email and password on a clearly laid out form.
		- I would like the website to log me in upon successful completion of the lob-up form.
- So that I can seamlessly access the site's functionality
	- When I enter invalid data on the log-up form:
		- I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
- So that I can try again without needing to refill forms I entered valid data into.

## Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login pages` to allow me to visit the site as a guest without signing up or logging in.
	- When I'm on either the `/signup` or `/login` pages:
		- I can click on a Demo User button to log me in and allow me access as a normal user.
- So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
	- While on any page of the site:
		- I can log out of my account and be redirected to a landing page.
- So that I can easily log out to keep my information secure.


# Matching

## Create Matches
**As a logged-in user**, I want to be able to match with other users to play games with based on my preferences.
- **When I’m on the `/match` page:**
  - I can specify my preferences by using a filter and see a list of potential matches one by one.
  - I can swipe right on a user (called 'Queueing')
  - I can swipe left on a user (called 'Dodging')
- **So that I can connect with other gamers who match my preferences.**

## View Matches
**As a logged-in user**, I want to be able to view all my matches.
- **When I’m on the `/match` page:**
  - I can see a list of users who have accepted my match requests.
- **So that I can easily see who I’ve matched with.**

## Update Matches
**As a logged-in user**, I want to be able to update my matches by deleting or starring them.
- **When I’m on the `/match` page:**
  - I can star matches I’m particularly interested in.
  - I can delete matches I’m no longer interested in.
- **So that I can organize my matches based on my interest level.**

## Delete Matches
**As a logged-in user**, I want to be able to delete matches that I no longer want to see.
- **When I’m on the `/match` page:**
  - I can click “Delete” next to a match to remove it.
- **So that I can keep my match list relevant to my current interests.**

# Games

## Add Games
**As a logged-in user**, I want to be able to add games to my profile.
- **When I’m on my profile page:**
  - I can select games from a list or search for specific titles to add to my profile.
- **So that I can showcase the games I enjoy playing.**

## View Games
**As a logged-in or logged-out user**, I want to be able to view the games listed on any user’s profile.
- **When I’m on a user’s profile or mini profile:**
  - I can see the list of games that the user has added to their profile.
- **So that I can learn about their gaming preferences.**

## Update Games
**As a logged-in user**, I want to be able to update the games and stats on my profile.
- **When I’m on my profile page:**
  - I can edit the game titles and update my in-game stats.
- **So that I can keep my profile up-to-date with my current gaming activity.**

## Delete Games
**As a logged-in user**, I want to be able to delete specific games from my profile.
- **When I’m on my profile page:**
  - I can remove any game from my profile.
- **So that I can manage the games listed on my profile as my preferences change.**

# Clips

## Create Clips
**As a logged-in user**, I want to be able to add clips of my gaming highlights and pin them to my profile.
- **When I’m on my profile page:**
  - I can upload video gaming clips, add a title, select the game it's from, and write a description.
- **So that I can share memorable gaming moments with others.**

## View Clips
**As a logged-in or logged-out user**, I want to be able to view clips on user profiles or mini profiles.
- **When I’m on a user’s profile or mini profile:**
  - I can watch the video clips they’ve shared.
- **So that I can see highlights of their gaming experience.**

## Update Clips
**As a logged-in user**, I want to be able to update the title and description of my clips.
- **When I’m on my profile page:**
  - I can edit the title or description of any clip I’ve posted.
- **So that I can correct or improve the information associated with my clips.**

## Delete Clips
**As a logged-in user**, I want to be able to delete clips from my profile.
- **When I’m on my profile page:**
  - I can remove any clip I no longer want displayed.
- **So that I can manage the content on my profile.**

# Messaging

## Send Messages
**As a logged-in user**, I want to be able to send messages to my matches.
- **When I’m on my chat page:**
  - I can type and send a message to a match.
- **So that I can communicate and plan gaming sessions.**

## View Messages
**As a logged-in user**, I want to be able to view sent and received messages with my matches.
- **When I’m on the `/chats` page:**
  - I can see a list of all messages exchanged with each match.
- **So that I can keep track of our conversations.**

## Update Messages
**As a logged-in user**, I want to be able to edit my sent messages.
- **When I’m on the `/chats` page:**
  - I can click “Edit” next to a sent message to modify its content.
- **So that I can correct any mistakes in my messages.**

## Delete Messages
**As a logged-in user**, I want to be able to delete messages with other users.
- **When I’m on the `/chats` page:**
  - I can delete any message I’ve sent or received.
- **So that I can remove messages I no longer want to keep.**

# Playdate User Ranking System

## Create Ratings
**As a logged-in user**, I want to be able to rate my matches to reflect my experience with them.
- **When I’m on a match’s mini profile:**
  - I can give a rating from one to ten rating points.
- **So that I can provide feedback on my gaming experience with them.**

## View Ratings
**As a logged-in or logged-out user**, I want to be able to view my own ratings and the ratings of others.
- **When I’m on a user’s mini profile:**
  - I can see the average rating they’ve received from other users based on their rating rank measured by how many points they have received which stacks and determines their ranking from Bronze to MVD (Most Valuable Duo).
- **So that I can gauge their reputation within the community.**

## Update Ratings
**As a logged-in user**, I want to be able to update my rating of a match.
- **When I’m on a match’s mini profile:**
  - I can change my rating to reflect my current opinion of them.
- **So that my rating is accurate and up-to-date.**

## Delete Ratings
**As a logged-in user**, I want to be able to revoke my rating on a match.
- **When I’m on a match’s mini profile:**
  - I can remove my rating entirely.
- **So that my previous rating no longer affects the match’s ranking.**

# Games Playlist

## Create Playlist
**As a logged-in user**, I want to be able to add games to a playlist with my match.
- **When I’m in the messaging chat:**
  - I can create a new playlist of games to play with my match.
- **So that we can easily plan our gaming sessions together.**

## View Playlist
**As a logged-in user**, I want to be able to view and manage the games playlist.
- **When I’m in the messaging chat:**
  - I can see all the games in our shared playlist.
- **So that we can decide which game to play together next.**

## Update Playlist
**As a logged-in user**, I want to be able to add or remove games from the playlist.
- **When I’m in the messaging chat:**
  - I can modify the playlist by adding or deleting games.
- **So that our playlist reflects our current gaming interests.**

## Delete Playlist
**As a logged-in user**, I want to be able to delete games from the playlist.
- **When I’m in the messaging chat:**
  - I can remove any game from the playlist.
- **So that our playlist stays relevant to our current preferences.**