## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
Firegram is a simple image sharing app designed to take advantage of the real time databases. The app allows users to keep updated on events in their friends' lives and interact by "liking" their posts. The user can also submit their own posts and each of their friends will recieve their status update instantly.

#### Audience
The main target of Firegram are teenagers who constantly use their mobile devices. Although these individuals have little disposable income now, I want Firegram stay a part of individuals lives so that the audience matures. Initially I am targeting Firegram just in the United States to limit the initial size to make it possible to scale at the same rate as the user base. 

#### Experience
As a normal user, I want to be able to open Firegram and quickly see everything my friends are up to and if something significant is happening I will post a photo.

As a power user, I want to be able to constantly post to my friends and followers as quick and get as many likes as possible.

**Similar apps:** Instagram, Flickr, Tubmlr, Twitter
[Back to top ^](#)

---

### Technical

#### Screens
* [list the different screens used in the app]
Log In:
![](https://github.com/wbrianw/Firegram/blob/master/Screenshots/Screen%20Shot%202016-06-28%20at%2010.01.01%20AM.png)

Timeline: 

![](https://github.com/wbrianw/Firegram/blob/master/Screenshots/Screen%20Shot%202016-06-28%20at%2010.01.59%20AM.png)

User Search: 

![](https://github.com/wbrianw/Firegram/blob/master/Screenshots/Screen%20Shot%202016-06-28%20at%2010.02.09%20AM.png)

#### External services
* Firebase
* Bond
* DateTools
* ConvenienceKit

#### Views, View Controllers, and other Classes
* Views
  * FriendSearchTableViewCell
  * PostHeaderViewCell
  * PostTableViewCell
* View Controllers
  * PhotoViewController
  * SignInView Controller
  * TimelineViewController
  * FriendSearchViewController
* Other Classes
  * Constants
  * FirebaseHelper
  * ErrorHandling
  * PhotoTakingHelper
  * Post
  * User

#### Data models
* User
  * Following
  * Username
* Likes
  * PostId
    * Users
* Posts
  * User
    * PostId
      * Date
      * Path (to firebase storage)
      * Username

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* [goals for the week]

#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]

#### Week 3
* [goals for the week]

#### Week 4
* [goals for the week, should be finishing all core features]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)