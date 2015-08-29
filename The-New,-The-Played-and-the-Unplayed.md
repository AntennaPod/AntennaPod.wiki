An episode in Antennapod runs through three stages, generally; from New to Unplayed.

| New  | Unplayed/Seen | Played |
------------- | ------------- | -------------
| Has a green NEW label | White text | Greyed-out text |
| Any item with no interaction with the user** | Any item which has been interacted with by the user**, but has not been played yet | Any item which has been played, or has been marked as played by the user
No action has been taken | - User added item to the queue<br>- User swiped item from new episodes<br>- User refreshed item's feed<br>- User downloaded item's media<br>- User marked all episodes of a feed as 'seen' (see [#1144](https://github.com/AntennaPod/AntennaPod/issues/1144)) | - User (manually) marked item as played<br>- User swiped item from queue<br>- User played item to the end<br>- Item was smart marked as played (item was played almost to the end) |
| Consequences (e.g. regarding auto-download)? |
| NL: nieuw | NL: niet afgespeeld | NL: afgespeeld |

** exception: When a new feed is added, only the first feed item remains *new*, the other items are marked as *unplayed*

## General

* A feed item is *new* as long as the user has not interacted with (and thereby noticed) it
* When new feed items are added, they start as *new*
 * Only exception: When a new feed is added, only the first feed item remains *new*, the other items are marked as *unplayed*

## No action
* Item media is auto downloaded
 * tomhennen: This would break an existing use case and likely frustrate users. They would have to manually clear all the items in New Episodes. I personally expect that, if I have automatic download enabled that that any item added to my queue will be in my Queue and not in the New Episodes list.  We may be able to resolve this by some change in terminology combined with another type of filter.  The key thing to note is that for people that use the auto download feature, we use (at least I use) the New Episodes list as a way to indicate which episodes I want downloaded.  E.g. I have auto download enabled, but only while charging. I refresh my feeds and see there are 10 items that are 'New'. I then swipe away the ones I know I don't want to listen to.  Later, when I plug in, only those episodes I want are downloaded.  If those auto-downloaded items were still marked 'New' then my list would be cluttered and I couldn't tell what was what.
* Item's feed is auto refreshed

## New → unplayed
* User adds item to the queue
* User swipe item from new episodes
* User refreshes item's feed
* User downloads item's media

## New or unplayed → played
* User marks item (manually) as played

## Unplayed → played
* User swipe item from queue
* User played item to the end
* Smart mark as played (item is played almost to the end)
* [not implemented] User swiped item from all episodes [item will stay on the list]
 * tomhennen: this will require some changes to DSLV so that things don't disappear and reappear.

