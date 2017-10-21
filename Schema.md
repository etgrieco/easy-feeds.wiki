User:

| key  | type  | note  |
|---|---|---|
|  id | integer  | required  |
| password_digest  |  integer | required   |
| session_token | integer  |  required  |
| email|  string  |  required, unique   |
| first_name | string  | required  |
| last_name | string |  |
| img_url | string |  | |

Feed

Example feed metadata:

```
<?xml version="1.0" encoding="UTF-8"?>
<rss xmlns:atom="http://www.w3.org/2005/Atom" xmlns:dc="http://purl.org/dc/elements/1.1/" version="2.0">

<atom:link href="http://www.politico.com/congress" rel="self" type="application/rss+xml"/>
<title>Congress</title>
<link>http://www.politico.com/congress</link>
<description>News, Analysis and Opinion from POLITICO</description>
<language>en-us</language>
<copyright>2017 POLITICO</copyright>
<pubDate>Thu, 19 Oct 2017 03:28:51 GMT</pubDate>
```

| key | type | note |
| --- | --- | --- |
| id | integer | required |
| title | string | required |
| rss_url | string | unique |
| description | string | |
| img_url | string | |
| favicon_url | string | |
| website_url | string | |
| topic_id | integer | fk: Topic (optional)|
| last_updated | timestamp | | |

Story

Example story metadata:

```
<item>
  <title>Senate staffers interview Lewandowski in Russia probe</title>
  <link>http://www.politico.com/story/2017/10/18/corey-lewandowski-senate-russia-investigation-243920</link>
  <description/>
  <pubDate>Wed, 18 Oct 2017 20:56:54 GMT</pubDate>
  <author>eschor@politico.com (Elana Schor)</author>
  <guid isPermaLink="true">http://www.politico.com/story/2017/10/18/corey-lewandowski-senate-russia-investigation-243920</guid>
</item>
```

| key | type | note |
| --- | --- | --- |
| id  | integer | required  |
| title | string |  required |
| author | string |  |
|  description  | string   |   |
|  summary  | string   |   |
|  link_url  | string   |   |
|  img_url  | string   |   |
|  feed_id  | integer   | fk: Feed (required) |
| pub_date | timestamp |  | |

Subscription    
(unique user/feed pair)


| key | type | note |
| --- | --- | --- |
| id  |  integer |required |
| user_id | integer | fk: User (required) |
| feed_id | integer | fk: Feed (required)| |
| title |  string | required |

Collection  
(unique user/subscription pair)

| key | type | note |
| --- | --- | --- |
| id | integer | required  |
| name | string | required |
| user_id | integer | fk: User  |
| subscription_id | integer | fk: Subscription |

Bonus

Favorite  
(unique user/story pair)

| key | type | note |
| --- | --- | --- |
| id  |  integer | required|
| user_id | integer | fk: User (required) |
| story_id | integer | fk: Story (required) | |

ReadStatus
(unique user/story pair)

| key | type | note |
| --- | --- | --- |
| id  |  integer |required |
| read | boolean | |
| user_id | integer | fk: User (required) |
| story_id | integer | fk: Story (required) | |



Topic

| key | type | note |
| --- | --- | --- |
| id | integer | required |
| name | string | required, unique |