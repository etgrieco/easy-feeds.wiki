*State Shape*
```javascript

{
  entities: {
    feeds: {
      byId: {
        3: {
          id: 3,
          title: "Everyday Hacking",
          favicon_url: "favicons/31342.jpg",
          website_url: "http://everydayhacking.com",
          unread_count: 8,
          description: "This is a description of the feed",
          subscription_title: "My custom title",
          subscription_id: 17
          stories: [13],
          collections: [2]
        },
        14: {
          id: 14,
          title: "The Baking Master",
          favicon_url: "favicons/12354.jpg",
          website_url: "http://thebakingmaster.com",
          unread_count: 21,
          description: "This is a description of the feed",
          subscription_title: "My custom title",
          subscription_id: 18
          stories: [3],
          collections: [1]
        }
      },
      // for discovering new feeds
      results: []
    },
    stories: {
      byId: {
        1: {
          id: 1,
          title: "Baking a cake",
          img_url: "story-header-gif",
          author: "Lenny Knowsitall",
          description: "Many people say that baking a cake is hard, but...",
          summary: "This is a summary",
          link: "http://thebakingmaster.com/story/baking-a-cake.html",
          feed: 14
          current_user_favorites: true,
          current_user_read: false
        },
        13: {
          id: 13,
          title: "Jailbreak your iPhone"
          img_url: "story-header-jpeg",
          author: "Lara Croft",
          description: "This is how you can jailbreak your iPhone",
          summary: "This is a summary",
          link: "http://everydayhacking.com/jailbreak-iphone.html",
          feed: 3,
          current_user_favorites: false,
          current_user_read: false
        },
      },
      //bonus feature: stories search
      results: []
    },
    collections: {
      byId {
        1: {
          id: 1,
          title: "Cooking",
          feed_ids: [14, 1, 33]
        },
        2: {
          id: 2,
          title: "Technology",
          feed_ids: [3, 12, 16]
        }
      },
      allIds: [1, 2]
    },
  },
  loading: {
    messages: []
  },
  ui: {
    // used for popout component
    component: null
  },
  errors: {
    session: ["Incorrect username/password combination"],
    feeds: ["Search cannot be blank"]
  },
  session: {
    currentUser: {
      id: 42,
      username: "muhammed360",
      img_url: "imagefarm.org/photo/face-pic.png"
    },
    // latest stories feed
    latest: [34, 65, 12],
    subscriptions: [3, 14]
  },
}
```
