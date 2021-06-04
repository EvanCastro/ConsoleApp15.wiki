# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
<img src = "https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/Social%20Network%20Case%20Diagram.JPG"/>
### UML: Class Diagram (14 marks)
<img src ="https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/Social%20Network%20class%20diagram.JPG"/>
## Testing (18 marks)
*Just add Screen Shots that cover all of the  Tests listed under Testing (9 tests) use as few screen shots as possible*

### Post Message testing
![Post Message](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/Postmessage.JPG)


### Post Image testing
![PostImage](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/PostImage.JPG)

### Display all testing
![Display all testing](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/DisplayAllPost.JPG?raw=true)

### Comment testing
![Adding Comment](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/addingcomment.jpg)
![](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/Addingcomment2.JPG)

### Search By author
![Search by Author](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/SearchbyAuthor.JPG)

### Remove Post
![Remove Post](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/RemovePost.JPG)

### Like post
![Like post](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/Likepost.JPG)
![](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/Likepost.JPG)

### Unlike post
![Unlike post](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/Unlikepost.jpg)
![Unlike post](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/Unlikepost2.jpg)








### Black Box Testing
### Validation
![Error message](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/Black%20box%20testing%201.JPG)
![Error message 2](https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App04/Black%20box%20testing%202.JPG)
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Limitation: Comments doesn't have an option to comment or like
2. Limitation: When a post is removed, posts number decreases by 1
3. Limitation: Post cannot be altered once posted
4. Improvement: Could include a log in feature
5. Improvement: Web page could be included