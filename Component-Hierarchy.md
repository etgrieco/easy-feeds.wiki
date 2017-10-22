# React Component Hierarchy

## General Layout
* MainPage
* SearchBar
  * StoriesSearch
  * UserProfile
* NavBar
  * CollectionsIndex
      * CollectionsIndexItem
  * NewFeedButton
* PopOut  
(conditionally renders for story view and profile edit)

## Session Form
* MainPage
  * SessionFormContainer
    * SessionFormModulo

## User
* PopOut
  * UserContainer
    * UserDetailsForm
      * UserImageForm

## Dashboard
* MainPage
  * ViewHeader
  * StoriesIndexContainer
    * StoriesIndex
      * StoryIndexItem
        * StoryButtons

## Article
* PopOut
  * ArticleContainer
    * ArticleView
      * ArticleButtons

## Discover (search for new feeds)
* MainPage
  * DiscoverContainer
  * DiscoverSearchInput
    * DiscoverIndexContainer
    * DiscoverIndexItem
      * SubscribeButton

## Collections
* NavBar
  * CollectionsIndexContainer
  * SettingsToggleButton
  * CollectionsIndex
    * CollectionsIndexItem
      * CollectionTitleInput
      * DeleteButton

## BONUS: Search (search for key terms among stories)
* SearchBar
  * SearchIndexContainer
    * SearchIndexItem (possibly reuse StoryIndexItem, with different CSS stylings)
