# Connfy Project Document Group 3-SM4

Aleksandar Todorov, Daniel Vaswani, Emanuil Karapachov, Kristiyan Strahilov, Kristian Hadzhikolev

## Concepting

How do we understand Connfy?

* Walking meetings
* ‘Sitting is the new smoking’, walking shows health and productivity benefits, not to mention, it's better for morale, which helps people in the long run
* Non-invasive during the meeting
* It should not replace meeting software completely
* It should be social in a way

As such we created a MoSCoW prioritization 

<img src="uploads/6ca9d4e46ebf81a8073f30c83e673683/image11.png" width="90%">

## Interaction / Design

<img src="uploads/3398a79ba24c04377883d5dddadfc317/image1.png" width="90%">
  
### What UX problems came up?

1. Making a reliable and convenient authentication experience

2. Underlying back-end logic and features should be significant enough to provide meaning and value to the user

3. Building non-intrusive interactions while in a meeting. The application under no circumstances should encourage people to use the app immersively in meetings, things like typing long texts will distract the user from the meeting. This would be counter-productive. However, if absolutely important it should be possible to do so

4. Understanding the different needs of people, do they want to be able to see their whole agenda of meetings for that day, weather  Connfy or not? 

5. A meaningful way to show users their walking meetings
   - Without unnecessary clutter, it should not look messy.
   - Displaying on-screen elements with intuitive icons

### Addressing UX problems
  
1. Separation of pages should the user decide to log in 
with Email and password.
                
* Logging in with Gmail in only 2 clicks.
* Microsoft to allow future outlook integration. 
so users can see their full agenda  

<img src="uploads/d8d9839cd4b3f5762280a8c4190c5047/image5.png" width="40%">
<img src="uploads/8aa4e2830375f5274714c6a2105fe278/image8.png" width="30%">

2. Hosted back-end server makes what we can do more versatile, We intercept all requests to the database to provide more control over what data is available

3. Voice notes can be made from the map screen, this does not interrupt the conversation being had during the meeting

4. Routes are as user expects, has many points, as opposed to just having a start point and end in the same place

<img src="uploads/a2b33138893304fa8eef35a8899fed18/image9.png" width="30%">

5. As part of a future implementation, if outlook integration is supported, these are the differences

<img src="uploads/ee035bf65062efb04e2d7af0e969a456/image6.png" width="90%">

Without outlook, you see all your connfy meetings only.

With Outlook present you have the ability to turn a non-Connfy meeting into a Connfy meeting

Meaningful ideas for future exploration

### External push notifications

* Health reminders (Reminders like to be well hydrated, fed, follow proper walking technique, posture etc.)
* Something like “remember to stretch” etc .
* Reminders to turn an outlook meeting into a Connfy meeting
* Reminders for opening the app if you haven't done that in a while

People get bombarded with notifications and annoyed easily by apps that abuse their power, it's an easy way to alienate them, however if it is controlled, it can be something that the user looks forward to, the frequency of these notifications should be no more than twice a week.

These ideas are explored further from a technical standpoint, with guided insights from us based on working on the technologies, going into what is feasible or what might take the most time.

### Networking
* Playful office leaderboard for walking should not feel forced, but rather something that incentivizes people to walk more and have fun in the process. 
* Open meetings; Allow people from the area / people from other companies to join and or see available Connfy meetings. This promotes idea sharing and collaboration across different fields and talents. 
* Route sharing among peers, along with people in the vicinity, can be strengthened with open meetings. Furthermore, people can “collect” routes of meetings that they have been on

## Professional Skills

Feedback Checkpoints

<img src="uploads/669bc044c0a18d2209ad4c31b516161e/image2.png" width="90%">
<img src="uploads/fb188020f018d43859c151cc44433498/image10.png" width="90%">
  
## Hardware
<img src="uploads/b88390c2318f8d1fc36a21d7258a9821/image7.png" width="40%">
Geo-location <br>

<img src="uploads/28e5dc01957885df1250d99f32b4fc56/image3.png" width="40%">
Walking routes, as it should be (Many points) <br>

<img src="uploads/199acf1197575dc651088b4e25efb709/image9.png" width="40%">
Sound recording  & Saving to external storage <br>

<img src="uploads/412e93b98c759cef191f45f924a640e0/image4.png" width="40%">
Reading a sound file (.mp3)

<br><br><br><br><br><br>

# Connfy Developer Document Group 3-SM4
Emanuil Karapachov, Aleksandar Todorov, Daniel Vaswani, Kristiyan Strahilov, Kristian Hadzhikolev

## Introduction
When our group was first introduced to the industry project we had to decide on what we are going to focus on (either design of the application or the tech side of the project). In our case we decided to focus on the tech side, by creating the backbones of the core of Connfy. We set ourselves a goal, to create something that could be used in the future by the next batch of students, or the Connfy developers themselves. In this document you can find a short description of the different technologies that our group decided to utilize, as well as an explanation regarding the features that we managed to implement during the couple of weeks we had to work on the project and some pointers regarding features that we did not have time to cover. 

## Technologies Used
Front-end - Kotlin

Group 3 was formed under the flag of Android development. Naturally when it comes to the front-end of Connfy we used Kotlin. Our decision behind the usage of Kotlin was mostly because there are a lot of advantages over other languages such as structured concurrency and safer code.

<img src="uploads/9e9e31963c0b6616db8a4e722d52bf3c/image1.png" width="90%">

### Back-end - Node

The server side—the back end of the project—is arguably its most important part. Among all possible back end development technologies to choose from, Node.js is one of the essentials. It encompasses the vast majority of modern business domains and actual cases. Additionally the decision was also made based on the database we decided to work with, due to the fact that Node.js works quite well with Firebase.

<img src="uploads/162541fa2a5bca475b639ebb7345b3eb/image2.png" width="90%">

### Database - Firebase

When it comes to the database we decided to work with a NoSQL one, because it is easy for programmers to transfer and store data for front and backend development.
Firebase Realtime database allows applications to approach cross-platform data within realtime after joining NoSQL cloud-storage. This Realtime database also enables you to work without internet connectivity. Even data is still being cached in the memory of your device when you are offline and start synchronizing after the internet connectivity.

### Tech Stack

We ended up choosing this tech stack as a whole, because we believe that all of the technologies listed are quite easy to use and navigate through. This would ensure that if somebody picks up our work, they would have an easy time working on or extending our backbones.

## Main Functionalities

### Multiple ways to sign in:
The project that we submitted has a couple of ways to sign in. You are able to either create a new Connfy account or use already existing Google or Microsoft accounts. In the case of somebody looking to extend or work on this part of the project, it should be noted that the Microsoft account sign in is not fully implemented. (See Future Implementation section of the document)

### Contacts:
We have created the backbones of a system that allows users to check up on their contacts list. This functionality is not fully implemented yet. In the submitted project users are allowed to check up on their contacts and invite people. However, based on the feedback that we received, it would be a nice addition to be able to look into people who are not in the contacts list. (See Future Implementation section of the document)

### Meeting creation:
When it comes to the core idea of Connfy it was all about being able to create an outdoor meeting and invite people to it. Our project handles this quite smoothly. The users are first asked to put up a title for the whole meeting. We have then implemented a date/time selector to the creating screen, allowing the users to customize those aspects of the meeting. Users are also able to invite people to the meeting from their contacts list.

### Route generation:
The route generation is part of the meeting creation. However, due to the complexity of it we decided to list it as a separate functionality. When a user creates a meeting, they can preview a map on their screen, which allows them to select different points. The route then is generated based on the preselected points from the users by giving them the fastest walking route.

### Voice notes:
The voice notes that are currently implemented are designed to work on Android 10 or lower. This is due to the fact that there were changes to Android 11 to the external storage and the permissions. This made it quite hard for us to implement the functionality itself for the newest versions. However, if somebody decides to look into the implementation for 11+ (API 30+) you should refer to using the scoped storage, rather than the external one that we used in our implementation.

## Future usage
In case somebody would like to test or work with our project there are a couple of things to keep in mind. Due to payment restrictions we have removed our credentials from the code of the project and placed appropriate comments there to inform what kind of a key should be present in the project to make it work properly again.

To properly run the project a Google maps api key with directions, an android sdk, a firebase project with enabled authentication (google / email password), firestore, service account for backend credentials are required.

## Future Implementation

### Outlook Integration
Based on our initial designs we wanted to integrate outlook properly, meaning we would be able to sign in with microsoft and also import outlook meetings. However, due to time constraints we were not able to complete that task. Furthermore, we have the ground work already done for the front-end regarding the outlook integration itself, so what is left to be done is to properly connect it with the backend for which in case of a future extension the Office 365 API should be looked into.

### Contacts list and invites

When it comes to the meeting creation our submitted project only works with people who are present in the user’s contact list. From our user testing and feedback that we received we came to the conclusion that it would be a good addition to allow users to invite people to meetings, who are not present in their contacts list. This could be easily done like the outlook integration by using the Office 365 API.

### Route duration and time
Another QoL update for future reference could be the route generation to give better information to the users. Some feedback that we got from our last demo meeting, was that it should be helpful for users to know the duration of their walking route. Unfortunately, due to time limitations, we were unable to look more into that topic, but we believe that by using the google maps API more extensively, it should be an easy inclusion for the future.