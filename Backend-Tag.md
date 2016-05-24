# Backend of Crowddriven Tag
Below all field data of de MySQL DB are described, partially the description of the waisda readme is processed:

## User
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
