### Register App To Firebase

First of all you should create an account on Firebase and register the app. (https://firebase.google.com/)

### Config project

On the root of the project, create a class called "firebase.conf.js", which will contain all the custom config of your app. 

You will need to fill that class with the following code:

`module.exports = {`
    `apiKey: YOUR_KEY,`
    `authDomain: YOUR_DOMAIN,`
    `databaseURL: YOUR_DB_URL,`
    `storageBucket: YOUR_STORAGE`
`};`

Replace the values with the ones you can find in your Firebase app screen, clicking on "Add firebase to your web app".

### Register and deploy

Now you need to register the app using the firebase CLI. Install it with npm:

`npm install -g firebase-cli`

Afterwards, login to your account with the following command:

`firebase login`

And deploy the app:

`npm run deploy`