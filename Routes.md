# EasyFeeds Routes

## Frontend Routes
* `/latest `- all feeds, main dashboard
* `/subscription/:subscriptionId` - view a specific feed
* `/collection/:CollectionTitle` - view a specific collection
* `/entry/:storyId` - link to story pullout
* `/reads` - bookmarked for reading later
* `/favorites` - favorites
* `/discover` - feed search landing page
* `/discover/search?{query}` - feed search

## API Endpoints
### `feeds`
* `GET /api/feeds/` - returns user's feeds data
* `GET /api/collections/` - returns user's collections info
* `GET /api/stories/`- returns relevant stories
* `GET /api/feeds/new` - returns new feeds for user to add

### `subscriptions`
* `POST /api/subscriptions` - add a subscription
* `PATCH /api/subscriptions/:id` - edit a subscription
* `DELETE /api/subscriptions/:id` - delete a subscription

### `collections`
* `POST /api/collections` - create a collection of feeds
* `PATCH /api/collections/:id` - update a collection's properties (i.e. title) & subscriptions (belonging feeds)
* `DELETE /api/collections/:id` - delete a collection

### `stories`   
(note: creation/deletion of stories handled on back-end, and therefore doesn't require an API)
* `GET /stories/:id`


### `readstatus`
* `PATCH /api/:readStatus` - manipulate read/unread status

### Bonus:

### `feeds`
* `GET /api/feeds/search?{query}` - feed search

### `stories`
* `GET /stories/search?{query}`

### `favorites`
* `POST /api/favorites` - add a favorite story
* `DELETE /api/favorites` - delete a favorite story


