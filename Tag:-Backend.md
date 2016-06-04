# Backend of Crowddriven Tag
Below all field data of de MySQL DB are described, the description of the waisda documentation is copied and extensions in DB are added:

## User
Table User models players who have registered or played at least one game. It has the following fields:

*  `id:` auto-incrementing ID
*  `creationDate:` date/time at which user record was created

The following fields are for registered users only and are mandatory:

*  `email:` email address of user
*  `name:` username for public display
*  `password:` encrypted and salted password

The following fields are for registered users only and are optional; they are only used in a user's public profile:

*  `dateOfBirth:` date of birth of user
*  `usernameFacebook:` Facebook username or profile URL
*  `usernameHyves:` Hyves username
*  `usernameTwitter:` Twitter username
*  `gender:` user's gender
*  `'isAdmin':` user is an administrator (allowed to access Admin panel)
*  `'rank_id':` the id of the received rank (check Rank table for explanation)
*  `'imageUrl':` if user uploads image the Path to the image 

## Video
Table Video has the following fields:

*  `id:` auto-incrementing ID
*  `title:` title of video for display in hyperlinks
*  `duration:` duration of video in ms
*  `imageUrl:` absolute URL of preview image
*  `enabled:` whether video is available for new games
*  `playerType:` either 'JW' or 'NPO' for the JWPlayer and Silverlight NPO player, respectively
*  `sourceUrl:` for playerType 'JW', absolute URL of video to play
*  `fragmentID:` for playerType 'NPO'
*  `sectionNid:` for playerType 'NPO'
*  `startTime:` for playerType 'NPO'
*  `channel:` Categorie of clip or video to filter on in vid-slider.

## Game
Table Game models games which link tag entries to videos in gaming sessions. It has the following fields:

*  `id:` auto-incrementing ID
*  `start:` date/time at which game starts (usually 20 seconds after game is created, to allow users to queue)
*  `initiator_id:` ID of user who created the game
*  `video_id:` ID of video tags are added to
*  `countExistingVideoTags:` number of tags that were added to the video the moment the game was created; used to determine whether the "players from the past" should be shown while players are waiting for the game to start

## Badges
The Badges are defined in this fields and are calculated every time a user visits the profile page, recap page or leaderbord.
*  `id:` auto-incrementing ID
*  `title:` title of specific badge
*  `scoring:` when threshold scoring is achieved specific badge per category will be shown
*  `imageUrl:` path to image of badge
*  `badge_group:` Categorie number of badge group.

## Rank
The ranks are defined in this fields and are calculated every time a user visits the profile page, recap page or leaderbord.
*  `id:` auto-incrementing ID
*  `title:` title of specific badge
*  `scoring:` when threshold scoring is achieved specific rank will be shown
*  `imageUrl:` path to image of rank

## Participant
Whenever a user joins a game, a record is created in this table. It is used to draw the participants list while players wait for a game to begin.

It has the following fields:

*  `id:` auto-incrementing ID
*  `user_id:` ID of user who joined the game
*  `game_id:` ID of game joined
*  `joinedOn:` date/time when user joined game

## TagEntry
Table TagEntry keeps track of what users entered what tags for what games. It has the following fields:

*  `id:` auto-incrementing ID
*  `dictionary:` name of dictionary normalizedTag was found in the moment the entry was created (see table DictionaryEntry below)
*  `normalizedTag:` normalized version of tag entered
*  `score:` score as computed by the score engine; might change later on as more matches become available
*  `tag:` tag as entered by user (unchanged)
*  `gametime:` time at which tag was entered, relative to start of video (in ms)
*  `typingDuration:` how long it took the user to type the tag (in ms)
*  `game_id:` ID of game for which tag was entered (join with table Game to find out video)
*  `owner_id:` ID of user who entered the tag
*  `matchingTagEntry_id:` ID of oldest matching tag, if any
*  `pioneer:` whether no matching tag was found the moment the tag was entered (see chapter Introduction for a detailed explanation)
    creationDate: absolute date/time at which tag was entered

## MatchingTag
Table MatchingTag contains pairs of normalized tags that allow tag entries to match and score more points. For example, the table could contain synonym pairs.

It has the following fields:

*  `lo:` low normalized element of the pair
*  `hi:` high normalized element of the pair

For each pair (lo, hi), lo < hi must be true, where < is the MySQL comparison operator, based on the database's current character encoding and collation.

## DictionaryEntry
Table DictionaryEntry is queried whenever a new tag is entered, to determine whether the normalized version of the entered tag matches any of the records on this table. If it does, field dictionary is set for the TagEntry record and the player is awarded extra points.

It has the following fields:

*  `normalizedTag:` the normalized version of the tag to match
*  `dictionary:` name of the dictionary to which the tag belongs

## Reset Password
Table ResetPassword contains a record for each password reset request. It has the following fields:

*  `id:` auto-incrementing ID
*  `user_id:` ID of user for which reset was requested
*  `resetKey:` encrypted and salted key
*  `creationDate:` date/time at which request was created
*  `resetDate:` date/time at which the request was honored (by user following link in email)

## Logs
In order to measure all the activity we have implemented a logging function. It has the following fields:

*  `id:` auto-incrementing ID
*  `clientip:` The ip of user
*  `userid:` When loggedin the userid, otherwise anonymous
*  `dated:` timestamp of action
*  `logger:` Via which controller or service action is actuated
*  `level:` Debug or Info
*  `action:` The action the user or server conducted
*  `message:` detailed message of action
*  `referer:` the referer to it's page
*  `user_agent:` user Browser en OS of user.

