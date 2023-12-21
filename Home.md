# Welcome to the MindMaster wiki!

## What is MindMaster
MindMaster supports students who cannot afford subscription based flash or students who don't have much time to make up ways to study for themselves and are always on the move. MindMaster is an app, and also web-based, that provides a free and easy way to create study sets on the go. Users can create decks that store flashcards and from these flashcards, MindMaster can quickly generate quizzes.

## Full-Stack Diagram 
<img width="599" alt="fullstack" src="https://github.com/DRRoche/MindMaster/assets/90437529/af2d45be-9fac-4898-8419-075892d85a40">


## Database Schema 


<img width="330" alt="realdatabaseschema" src="https://github.com/DRRoche/MindMaster/assets/90437529/5e2d7741-5b29-4fa3-9f30-f9d9bf6e70be">



## App Screens and Descriptions of Blocks

### LoginScreen 

<img width="248" alt="signinpic" src="https://github.com/DRRoche/MindMaster/assets/90437529/2a2f8681-56d9-4b6c-9d5b-e8b248b507b0">
<img width="263" alt="signuppic" src="https://github.com/DRRoche/MindMaster/assets/90437529/092a1a97-ab40-4d6c-a1fc-8a83c7fbdeff">


<img width="722" alt="signincode" src="https://github.com/DRRoche/MindMaster/assets/90437529/944e414a-e91e-48c3-a139-e52dd15ec7d8"> <br>


<img width="700" alt="signinup" src="https://github.com/DRRoche/MindMaster/assets/90437529/6f025db4-af90-409d-8450-50fee5d3242a"> <br>
In the screenshot above we have two functions. <br>
Signup Function: The signup function takes the information the user inputs and inputs it into Firebase's signup function provided by Thunkable. If the user wants to save their user information to their device, it will be stored on a variable email and variable password. <br>
Signin Function: The signin function takes the user input information and sends that to Firebase to authenticate the user. If there's an error like an incorrect password or email, the error will be shown in the error label. Also, the signin function has a check to make sure it has deckCount and deckHolder objects in the Firebase, if not, it will create it in the user's object in Firebase's Realtime database. <br>

### mainScreen 

### cardCreationScreen 
<img src="https://github.com/DRRoche/MindMaster/blob/main/res/cardCreation-Multi.png">
<img src="https://github.com/DRRoche/MindMaster/blob/main/res/cardCreation-trueFalse.png">
<img src="https://github.com/DRRoche/MindMaster/blob/main/res/cardCreation-deckSelect.png"><br>
<img src="https://github.com/DRRoche/MindMaster/blob/main/res/cardCreationBlocksVariables.PNG">
<img src="https://github.com/DRRoche/MindMaster/blob/main/res/cardCreationBlocksControl1.PNG">
<img src="https://github.com/DRRoche/MindMaster/blob/main/res/cardCreationBlocksControl2.PNG">
<img src="https://github.com/DRRoche/MindMaster/blob/main/res/cardCreationBlocksControl3.PNG">
<img src="https://github.com/DRRoche/MindMaster/blob/main/res/cardCreationBlocksControl4.PNG">
<img src="https://github.com/DRRoche/MindMaster/blob/main/res/cardCreationBlocksFunctions.PNG">

<br>

### cardDeckScreen
![cardviewer](https://github.com/DRRoche/MindMaster/assets/90418024/924aead9-7f9d-401b-87aa-a3080f8bbe82)
![deckscreen](https://github.com/DRRoche/MindMaster/assets/90418024/7593f5f5-4bbf-4383-9784-53a06e0c526c)
![cardscreen](https://github.com/DRRoche/MindMaster/assets/90418024/9ed7a43f-0dc9-4895-88a7-c868a24df1c7)
![main12](https://github.com/DRRoche/MindMaster/assets/90418024/801c4d29-be6e-4eaf-b6b7-1dd6d9990570)

The deck item clicked, is the main function behind the showing of the deck/card list. Click on deck items revolves around the state that your currently in when viewing the list. The first view state is deck. This is the state your in whenever you open the deck viewer screen. When you are in deck state, and you click on an item in the list, the current deck you are viewing will be updated, and you state will be changed. The state it will be changed to card. This state means that your currently viewing cards. When you click on objects in the list in the cards state, you will have you state changed to inCard, meaning that your in the card viewing its contents. 

### quickQuizScreen
<img width="266" alt="settingpic" src="https://github.com/DRRoche/MindMaster/assets/123436875/53d2b50c-5fb8-4643-aeff-a7e29e99c3c7">
<img width="266" alt="settingpic" src="https://github.com/DRRoche/MindMaster/assets/123436875/6521bcbc-d006-48ce-b678-1170d990eec5">
<img width="266" alt="settingpic" src="https://github.com/DRRoche/MindMaster/assets/123436875/68c00189-b8c6-4db9-8a66-9577d91ba127">

<img width="600" alt="settingpic" src="https://github.com/DRRoche/MindMaster/assets/123436875/ce2b09db-e3a2-40bf-a97f-1357dc5a83f8">
<img width="600" alt="settingpic" src="https://github.com/DRRoche/MindMaster/assets/123436875/f0c04dcb-387e-450c-b5a7-b98dc176da90">
<img width="600" alt="settingpic" src="https://github.com/DRRoche/MindMaster/assets/123436875/c2400dca-0446-418d-babd-9d991ad8db59">
<img width="600" alt="settingpic" src="https://github.com/DRRoche/MindMaster/assets/123436875/535c19f3-3ea2-4bf6-a6d4-b60635305b58">
<img width="600" alt="settingpic" src="https://github.com/DRRoche/MindMaster/assets/123436875/6f3c08bd-aeae-4f19-9acf-a818e1e4812a">

Because the quiz can have two seperate types of questions (multiple choice / true or false) the code had to be made to account for that when generating the quiz. This is done by checking the question type of the current card before its question is generated. This is possible since when the card is created the user has to chose what type of question the card will have and this trait is saved into our database. Then when the question is being made we simply check the saved question type to see how to generate the card. Each question type has been given its own function in the code to help make this process easier, so when a card type is determined the corresponding function is called to generate the card.

### SettingScreen 
<img width="266" alt="settingpic" src="https://github.com/DRRoche/MindMaster/assets/90437529/aaf74e2e-5cc6-43ae-b2b8-44c2ad0ddf22">

![image](https://github.com/DRRoche/MindMaster/assets/90437529/b4b635a5-3a08-4515-8218-b8a0afb7ffd0)
<img width="713" alt="setting1" src="https://github.com/DRRoche/MindMaster/assets/90437529/e5cf1ab4-bc44-427b-bbfe-835e91c70790"><br>
The confirm_Password_Btn is used to check to make sure the user-inputted password is the same as the password stored in Firebase. In addition to this, if the user is trying to reset their password and they click the option on the UI, then when they click confirm passwords, the app will send the user an email to reset their password. 
