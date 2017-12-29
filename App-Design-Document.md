**Objective**

This app allows users to:
* create groups
* send news articles to each other in a fast and efficient manner
* organize articles by tags
* save articles of interest

**Audience**

This app mainly targets people who are interested in current events or who may use news articles in activities such as extemporaneous speaking or debate. It is suitable for most age groups ranging from 15-30.

**Experience**

As a normal user, I want to be able to:

* read articles
* send interesting articles to different groups I create
* organize these articles by tags
* save articles of personal interest

**Technical**

_Screens_

* Log In Screen
* Home Screen (displaying groups)
* Create Group Screen
* Search Members Screen
* Join Group Screen
* Sent News Screen
* Detailed News Screen
* Personal Archives Screen
* All News Screen
* Detailed All News Screen
* Send News Screen
* Personal Info Screen
* Edit Personal Info Screen
* External services
* Firebase (for users)
* Connection to news sites (Guardian, BBC, etc.) through News API

**Views, View Controllers, and other Classes**

_Views:_

* Group Cell
   * display user's groups
   * display title and user count
* News Cell
   * display articles sent in chat
   * display title, time, source, and tags
* All News Cell
   * display all articles
   * display title, time, source, and summary

_View Controllers:_

* LogInViewController
   * asks user for username, email, password, name, about me
* HomeViewController
   * table View Controller with all groups user has joined
   * has "Join Group" and "Create Group" function at the top
* CreateGroupViewController
   * asks for group name and members list
* SearchMembersViewController
   * allows user to search for other users and add them into new group
* JoinGroupViewController
   * allows user to search for existing groups and join them
* SentNewsViewController
   * Table View Controller with all the news sent in a group (displays news title, source, date, and tags)
   * has search function at top to allows users to search for articles through tags
* DetailedNewsViewController
   * displays full article
   * has a save function for article to be saved to personal archives
* PersonalArchiveViewController
   * Table View Controller with all the news that user has saved
* AllNewsViewController
   * Table View Controller with news from all news sites
   * displays news title, source, date, and short description
* DetailedAllNewsViewController
   * displays full article
* SendNewsViewController
   * allows user to send articles in specified chat
   * allows user to add tags
* PersonalInfoViewController
   * displays user's username, name, and about me
* EditPersonalInfoViewController
   * allows user to edit username, password, email, name, and about me

_Other Classes:_

* UserService
   * add new users into Firebase
   * edit user information in Firebase (such as name)
   * retrieve users from Firebase
* NewsService
   * add news article UIDs into Firebase
   * retrieve users from Firebase
* GroupService
   * add new groups into Firebase
   * edit group information in Firebase (such as group name)
   * retrieve groups from Firebase

**Data models**

* User
   * stores user's groups, uid, username, name, password, and about me
* News
   * stores id, title, timestamp, summary, article link, and tags
* Group
   * stores an array of article ids and user ids

**MVP Milestones**

[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

_Week 1_

TUESDAY (LAYOUT)
* create prototype (1 hours)
* choose and download APIs (2.5 hours)
* create rough layout structure, view controllers, folders, etc + finish Welcome screen (2.5 hours)

WEDNESDAY (LOGIN + GROUP)
* Firebase User setup + Log In screen (4 hours)
* user root node with child nodes: username, name, uid, password, email, about me, groups_joined
* create User model (2 hours)
* vars: username, name, uid, password, email, about me, groups joined

THURSDAY (GROUP FEATURES)
* design and code Group model (2 hours)
* vars: array of news ids and user ids
* create Home View Controller (which will display groups) (4 hours)
* implement table view delegate and data source
* cells will display group name and user count

FRIDAY (COMMUNICATION)
* make Create Group Screen + Search Members Screen (3 hours)
* asks for group name and members list (redirects to Search Members screen)
* searches through Firebase to find users based on username, adds to member list
* make Members Screen + Search All Members Screen (3 hours)
* searches through Firebase to find members to add to your group

_Week 2_

MONDAY
* finish the Members Screen + add search/add function to Search All Members Screen (3 hours)
* work on News model (3 hours)
* vars: news title, timestamp, source, id, summary, and tags

TUESDAY
* finish News model (3 hours)
* work on Profile page (3 hours)

WEDNESDAY
* finish Profile page (3 hours)
* work on All News Screen (3 hours)
* use news APIs to connect to news sites
* implement Table View delegate and data source
* cells will display: title, time, source, and summary

THURSDAY
* finish All News Screen (3 hours)
* use news APIs to connect to news sites
* implement Table View delegate and data source
* cells will display: title, time, source, and summary
* work on Send News screen (3 hours)
* allows user to send news into specified groups and add tags

FRIDAY
* finish Send News screen (3 hours)
* allows user to send news into specified groups and add tags
* Work on Sent News Screen (3 hours)

_Week 3_

MONDAY
* Finish Sent News Screen (3 hours)
* Search function (3 hours)
* displays all news that match the hashtag user searched for

TUESDAY
* work on errors and problems discovered

WEDNESDAY
* create the ability to save articles (2 hours)
* to be implemented in Detailed News Screen
* start Personal Archives Screen and View Controller (4 hours)
* displays all the articles that a user has saved

THURSDAY
* finish Personal Archives Screen and View Controller (2 hours)
* displays all the articles that a user has saved
* work on anything unfinished (3 hours)

FRIDAY
* work on anything unfinished (5 hours)
* figure out username in group thing (when you change a username, it should change in the group too)

_Week 4_

MONDAY
* add highlight functionality to articles (3 hours)
* find out and implement how to remove data from Firebase after 20-30 days (3 hours)

TUESDAY
* add like functionality to articles (3 hours)
* work on anything unfinished (3 hours)

WEDNESDAY
* make everything look prettier (design-wise) (6 hours)

THURSDAY (APP DEVELOPER + GUIDELINES)
* review App Store guidelines (2 hours)
* check if app follows guidelines (2 hours)
* create Apple developer account (2 hours)

FRIDAY (APP DESCRIPTION)
* finish app icon (3 hours)
* finish app description and key words (3 hours)