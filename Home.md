# Welcome to the MindMaster wiki!

## What is MindMaster
MindMaster supports students who cannot afford subscription based flash or students who don't have much time to make up ways to study for themselves and are always on the move. MindMaster is an app, and also web-based, that provides a free and easy way to create study sets on the go. Users can create decks that store flashcards and from these flashcards, MindMaster can quickly generate quizzes.

## Full-Stack Diagram 


## Database Schema 

## App Screens and Descriptions of Blocks

### LoginScreen 

<img src = "https://github.com/DRRoche/MindMaster/assets/90437529/1ccc3c0a-3e9f-446f-95ca-d471f1a02454" width = "400" height = "400"> <br>
In the screenshot above we have to function. <br>
Signup Function: The signup function takes the information the user inputs and inputs it into firebase's signup function provided by thunkable. If the user wants to save their user information to their device, it will be stored onto variable email and variable password. <br>
Signin Function: The signin function takes the user inputed information and sends that to firebase's to authenticate the user. If there's an error like incorrect password or email, the error will be shown in the error label. Also, the signin function has a check to make sure it has deckCount and deckHolder object in the firebase, if not, it will create it in the users object in firebase's realtime database. 
### mainScreen 

### cardCreationScreen 

### cardDeckScreen

### quickQuizScreen

### SettingScreen 



