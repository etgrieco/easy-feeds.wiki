# React Component Hierarchy

## General
* SearchHeader
* NavSidebar
* MainPage

## Session Form
* SessionFormContainer
* SessionFormModulo


## User
* UserContainer
  * UserDetailsForm
  * UserImageForm

## Dashboard/Collections/Feeds/Favorites
* StoriesIndexContainer
  * StoriesIndex
    * StoryIndexItem
      * StoryButtons

## Article
* ArticleContainer
  * ArticleView
    * ArticleButtons (reuse StoryButtons?)
  * BONUS: ArticleView multimedia support

## Discover (search for new feeds)
* DiscoverIndexContainer
  * DiscoverIndexItem
    * SubscribeButton

## BONUS: Search (search for key terms among stories)
* SearchIndexContainer
  * SearchIndexItem (possibly reuse StoryIndexItem, with different CSS stylings)
