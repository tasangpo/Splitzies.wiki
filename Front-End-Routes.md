``` JS 
Organization for Frontend Components:
Root
App
NavSidebar
NavLinks
CurrentUserBlurb
[ Main Component ]
RightBar
The following routes will be defined in the App Component, and will render the components as the [Main Component] above. The NavSideBar and RightBar components are not rendered for the / or /login routes.

If not logged in:
/
SplashContent
LoginHeader
JoinPrompt
/login
LoginForm Note: We cannot have a shared session form for signup/sign in as they are quite different from each other for Twitter.
Either:
/explore
SearchBar
MeowsIndex
MeowsIndexItem
/users/:userId
ProfileBanner
UserInfo
ProfileTabs
MeowsIndex
MeowsIndexItem
/meows/:meowId
MeowDetails
RepliesIndex
ReplyIndexItem
/replies/:replyId
ParentMeowDetails
ReplyDetails
RepliesIndex
ReplyIndexItem
/search
SearchBar
ResultsTab
Top (may be "Latest"/"People" instead, which will simply be indexes with index items)
TopMeows
MeowIndexItem
People
UserIndexItem
MeowsIndex
MeowIndexItem
If logged in:
/ (exact)
Redirects to /home
/home
MeowForm
MeowsIndex
MeowsIndexItem
Modals:
signup
settings
meow
reply
profileDetails

```