## Local Testing
Installing dependancies requires npm to be installed on the local machine. 

Running ``` npm install``` in the root directory will install all dependancies for the backend and front end application for local testing.

Running ``` npm start``` in the root directory will install all dependancies and start a local emulator for testing purposes.

Running ``` cd functions&&firebase emulators:exec --project <PROJECT_NAME_HERE> --only firestore,functions 'npm test' ``` will run a suite of tests on the back-end firestore functions.
