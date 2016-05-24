# Backend of Crowddriven Tag
Below all field data of de MySQL DB are described, partially the description of the waisda readme is processed:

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
## Participant
## TagEntry
## MatchingTag
## DictionaryEntry
## Reset Password
## Badges
## Rank
