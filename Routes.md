# EasyFeeds Routes

## Frontend Routes
* `/login`
* `/signup`
* `/account/profile` - show/edit account information
* `/latest `- all feeds, main dashboard
* `/subscriptions/:subscriptionTitle` - show a specific subscription
* `/subscriptions/organize` - landing page to edit/delete subscriptions
* `/collections/:CollectionTitle` - view a specific collection (index of stories)
* `/collections/organize` - landing page to edit/delete collections
* `/entries/:storyId` - link to story pullout
* `/discover` - feed search landing page
* `/discover/search?{query}` - feed search

Bonus FE Routes:
* `/bookmarks` - bookmarked for reading later
* `/favorites` - favorites

## API Endpoints

### `users`
Note: user information is session-restricted, so ids in path are unnecessary

* `GET /api/users`
* `POST /api/users`
* `PATCH /api/users`

### `session`
* `POST /api/session`
* `DELETE /api/session`

### `feeds`
* `GET /api/feeds/` - returns user's feeds with recent stories (read/unread status is user-restricted)
* `POST /api/feeds/` - adds feed (data: RSS URI)
* `GET /api/feeds/search?{query}` - search among db's existing feeds (for discover page)

~~### `subscriptions`
Note: all subscriptions are user-restricted
* `POST /api/subscriptions` - fetch subscription properties
* `POST /api/subscriptions` - add a subscription
* `PATCH /api/subscriptions/:id` - edit a subscription
* `DELETE /api/subscriptions/:id` - delete a subscription~~ can be handled through current_user's feeds?

### `collections`
Note: all collections are user-restricted
* ~~`GET /api/collections` - returns user's entire collections info~~ can be sent via `GET /api/users`
* `POST /api/collections` - create a collection of feeds
* `GET /api/collections/:id` - return specific collections info
* `PATCH /api/collections/:id` - update a collection's properties (i.e. title) & subscriptions (belonging feeds)
* `DELETE /api/collections/:id` - delete a collection

### `stories`   
(Note: Creation of stories is not handled directly by user-input. Instead, it it automatically created on the back-end. When a user refreshes a feed, this will trigger a back-end fetch from another website's RSS API. Then, new stories are added to the database automatically. Once this is complete, new stories from refreshed feed(s) are sent to the user, with the associated data, such as feed association & the user's read status.)

* `GET /api/feeds/:feedId/stories/` - triggers backend feed fetch/parse and returns feed's stories

### `readstatus`
* `PATCH /api/stories/:storyId/readstatus` - manipulate read/unread status

### Bonus API:

#### `stories`
* `GET /api/stories/search?{query}`

#### `favorites`
* `POST /api/favorites` - add a favorite story
* `DELETE /api/favorites` - delete a favorite story


