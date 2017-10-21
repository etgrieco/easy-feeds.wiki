# EasyFeeds Routes

## Frontend Routes
* `/latest `- all feeds, main dashboard
* `/subscription/:subscriptionTitle` - view a specific subscription (index of stories + user's descriptive title for the feed)
* `/collection/:CollectionTitle` - view a specific collection (index of stories)
* `/entry/:storyId` - link to story pullout
* `/bookmarks` - bookmarked for reading later
* `/favorites` - favorites
* `/discover` - feed search landing page
* `/discover/search?{query}` - feed search

## API Endpoints
### `feeds`
* `GET /api/feeds/` - returns user's feeds data
* `GET /api/collections/` - returns user's collections info
* `GET /api/stories/`- returns relevant stories
* `GET /api/feeds/new` - returns new feeds for user to add
* `GET /api/feeds/search?{query}` - feed search (for discover page)

### `subscriptions`
* `POST /api/subscriptions` - add a subscription
* `PATCH /api/subscriptions/:id` - edit a subscription
* `DELETE /api/subscriptions/:id` - delete a subscription

### `collections`
* `POST /api/collections` - create a collection of feeds
* `PATCH /api/collections/:id` - update a collection's properties (i.e. title) & subscriptions (belonging feeds)
* `DELETE /api/collections/:id` - delete a collection

### `stories`   
(Note: Creation of stories is not handled directly by user-input. Instead, it it automatically created on the back-end. When a user refreshes a feed, this will trigger a back-end fetch from another website's RSS API. Then, new stories are added to the database automatically. Once this is complete, new stories from refreshed feed(s) are sent to the user, with the associated data, such as feed association & the user's read status.)

* `GET /feeds/:feedId/stories/`

### `readstatus`
* `PATCH /api/stories/:storyId/readstatus` - manipulate read/unread status

### Bonus:

### `stories`
* `GET /stories/search?{query}`

### `favorites`
* `POST /api/favorites` - add a favorite story
* `DELETE /api/favorites` - delete a favorite story


