# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  
[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.
You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 
[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    
You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 
*to be replaced by the student*
[Example Use Case Diagram]()
*to be replaced by the student*      
[Example Use Case Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Diagrams/App04%20UseCaseDiagram.pdf)

![App04uml](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/629ee5e0-fc02-4044-b022-ebba0c2f56a1)

### UML: Class Diagram
*to be replaced by the student*
*to be replaced by the student*      
![Class Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Inheritance.jpg)

## Testing
*Just add a screen shot of the 9 features listed*

![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/2b57264d-9418-403b-b50e-627f28f96b8a)

![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/d15a0b50-ef4a-4a4b-8d75-bc39e830ddb6)

![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/ef1046f7-9e40-47a1-a1f6-a6babe872e30)

![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/1defb08c-44ce-459c-910a-ca0dc0a9b07e)

![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/430b4f96-a9a9-4bd0-8f3e-b8b123716ea9)

![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/b644dec2-67d9-4358-8d5d-776d5f89c91d)

![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/17d69701-c419-472e-9680-52a9645d3be5)

![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/329551ff-4630-4bc8-9d40-236bb412ea16)

![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/183230fe-fced-4df5-a53e-74a6bcd1ac06)


### Black Box Testing
*NONE*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Would be better if there was a emoji reaction feactures for users to react to posts with the emojis and comment on the posts with the emojis.
2. There could of been a comment deletion feature that would detect rude and innapropriate comments on the post and then delete them.
3. There could of been a feature for users to comment using Gif on the posts.
4. There could of been a trending topic section which shows the posts with the most comments and likes.
5. There could of been a notificiation feature that would notify the users whenever a new post is posted and also notify thwe person who posted the posts whenever a user likes or comments on the post.