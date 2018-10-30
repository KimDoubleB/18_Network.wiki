1. The title
ELOC(Estimate Level Of Contribution)
 
2. Main goal
We aim to create a program for smooth operation and communication at the time of Term Project, not the existing simple chat program.
By providing some conditions through the program, we measure the contribution of team members to the project and prevent the FREE RIDERs by letting them know how much each team member participated at the end of the project.

3. Brief description of project
When we do a group project, we can use ELOC to measure the user's contribution to the team member from the moment the project room is created to the moment it ends. All activities are graded to measure fair and equitable objective contributions.

4. Contents
 4-1. Log-in
Sign up: ID(Check duplication), Password, Name 
Log in with ID,Password.

 4-2. Identify project information and Create new chatting 
Identify role of each member
Confirm name of project, total number, timeline(deadline), information about member
Press on ‘+(Create)’ button then create chatting.

 4-3. Chatting
Filtering by swear words.

  4-3-1. Main Chatting(Per project)
When the period expires, you measure the contribution of each team member except me, and when all team members have finished measuring their contribution, the entire team member contribution is displayed in the main chat window.
Button for jumping to role chat.
Button for confirming information about members.

  4-3-2. Role Chatting(By same role in the project)
It automatically creates a chat room between members of the same role in the project.
Unlike existing chats, you can talk about things related job of role without having to worry about members with different roles, and you can talk without using an entire member chat that records legacy announcements and important information.
Button for jumping to main chat window.
Button for confirming information about members.

  4-3-3. Whisper Chatting
If you click the name of the target, a chat window is created and you can chat with the person whom you want.
Or you can send it directly from the main chat window with shortcut.
Button for jumping to main chat window.
Button for jumping to role chat.

 4-4. Marking contribution rate.
Based on the number of chats, the number of shared links, and the contribution of team members at the end of the project, the final contribution is measured by dividing each item by percentage.
Attendance time, event participation rate, etc. will continue to be designed and added.

  4-5. Additional planned.
Event function
File upload function
File sharing function

5. Required technology for implementation

 5-1. Client
5-1-1. Sign up client account
5-1-2. Chatting 
5-1-3. Crate/Delete project

 5-2. Server
5-2-1. Calculate contribution
In the database, the total chat log for each project measures the contribution by taking into account the total number of links, the number of chats and the number of codes uploaded.
  
5-2-2.  Manage your chat history
It has all the chat logs in the database, so users can see the past history when they connect at any time.

 5-3. Database
   5-3-1. Manage table
User information
- By specifying the ID as the primary key, ID duplication is prevented in the database at the time of member registration.
- Organize table by ID(primary key), password and name.
Project information
-  Organize tables by Project number(Primary key), deadline, role and team member name(foreign key)

   5-3-2. Interworking with Java (with JDBC)
 
6. Key features
- Specialized chatting program on group assignment which can complete assignment more easily than before.
- Create additional chatting window on  the currently open chat window easily and don’t need to back for creating new chat window like other chat applications
- Auto-send assignment result to professor and don’t need to worry about uploading.
- Make clean chat circumstance by filtering swear word.

7. Member information & roles
 All member should to handle java,DB (JDBC) but, 
 - 201434076 Kang beong hyun/ improve GUI components
 - 201434091 Kim bo bae/ Optimization overall  JAVA code
 - 201631513 Hwang byung hoon/ Attach additional function and beta-test
 - 201735862 Lee ye seul/  Optimization overall  SQL
 - 201735878 Jung ju hwan/ Server manager
	
 
8. Timeline

10/30
(1 week)
Project Proposal upload in Wiki page
2 week
Create base chatting program
(Using  java socket)
3 week
Interlink java with DB.
(Using java JDBC and 1 PC responsible for server and DB)
4 week
Add bounded function(Auto-sending-email-to professor,contributing system,role chat,whisper,filtering)
5 week
Add function(if possible)(Event handler,Upload File,memorize log time)
6 week
Optimization and Improve GUI for visualization
12/13
(7 week)
Final Presentation


> ss> ss
***
s
***

***

***

***

***
### dsfdsf## df