# Welcome to the MindMaster wiki!

## What is MindMaster
MindMaster supports students who cannot afford subscription based flash or students who don't have much time to make up ways to study for themselves and are always on the move. MindMaster is an app, and also web-based, that provides a free and easy way to create study sets on the go. Users can create decks that store flashcards and from these flashcards, MindMaster can quickly generate quizzes.

## Full-Stack Diagram 
<img width="599" alt="fullstack" src="https://github.com/DRRoche/MindMaster/assets/90437529/af2d45be-9fac-4898-8419-075892d85a40">


## Database Schema 

{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "users": {
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "properties": {
          "cardDeckHolder": {
            "type": "object",
            "additionalProperties": {
              "type": "object",
              "properties": {
                "cardCount": { "type": "integer" },
                "cards": {
                  "type": "object",
                  "additionalProperties": {
                    "type": "object",
                    "properties": {
                      "back": {
                        "type": "object",
                        "properties": {
                          "correct": { "type": ["string", "boolean"] },
                          "incorrect1": { "type": ["string", "boolean"] },
                          "incorrect2": { "type": ["string", "boolean"] },
                          "incorrect3": { "type": ["string", "boolean"] }
                        },
                        "required": ["correct"]
                      },
                      "front": { "type": "string" },
                      "questionType": { "type": "string", "enum": ["multichoice", "truefalse"] }
                    },
                    "required": ["back", "front", "questionType"]
                  }
                }
              },
              "required": ["cardCount", "cards"]
            }
          },
          "deckCount": { "type": "integer" },
          "personalInfo": {
            "type": "object",
            "properties": {
              "userName": { "type": "string" }
            },
            "required": ["userName"]
          }
        },
        "required": ["cardDeckHolder", "deckCount", "personalInfo"]
      }
    }
  },
  "required": ["users"]
}


## App Screens and Descriptions of Blocks

### LoginScreen 

<img width="722" alt="signincode" src="https://github.com/DRRoche/MindMaster/assets/90437529/944e414a-e91e-48c3-a139-e52dd15ec7d8"> <br>


<img width="700" alt="signinup" src="https://github.com/DRRoche/MindMaster/assets/90437529/6f025db4-af90-409d-8450-50fee5d3242a"> <br>
In the screenshot above we have two functions. <br>
Signup Function: The signup function takes the information the user inputs and inputs it into Firebase's signup function provided by Thunkable. If the user wants to save their user information to their device, it will be stored on a variable email and variable password. <br>
Signin Function: The signin function takes the user input information and sends that to Firebase to authenticate the user. If there's an error like an incorrect password or email, the error will be shown in the error label. Also, the signin function has a check to make sure it has deckCount and deckHolder objects in the Firebase, if not, it will create it in the user's object in Firebase's Realtime database. <br>

### mainScreen 

### cardCreationScreen 

<img alt="cardcreatemulti" src=https://github.com/DRRoche/MindMaster/assets/123427914/35362bcd-a4e4-4ff7-8872-ffcc8261cd31>
<img alt="cardcreatetruefalse" src=https://github.com/DRRoche/MindMaster/assets/123427914/e895b335-776c-49e8-b479-a655c869db16>
<img alt="cardcreatedeckselect" src=https://github.com/DRRoche/MindMaster/assets/123427914/8cabc7c0-4572-4b98-a727-40f00ea278d6>


<br>

### cardDeckScreen

### quickQuizScreen

### SettingScreen 
![image](https://github.com/DRRoche/MindMaster/assets/90437529/b4b635a5-3a08-4515-8218-b8a0afb7ffd0)
<img width="713" alt="setting1" src="https://github.com/DRRoche/MindMaster/assets/90437529/e5cf1ab4-bc44-427b-bbfe-835e91c70790"><br>
The confirm_Password_Btn is used to check to make sure the user-inputted password is the same as the password stored in Firebase. In addition to this, if the user is trying to reset their password and they click the option on the UI, then when they click confirm passwords, the app will send the user an email to reset their password. 
