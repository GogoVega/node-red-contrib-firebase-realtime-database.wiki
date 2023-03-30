Follow the next steps to create a Firebase realtime database:

## Build Project

Go to the Firebase [website](https://firebase.google.com) and click on `Get started`

<img width="1427" alt="Capture d’écran 2023-03-30 à 12 49 33" src="https://user-images.githubusercontent.com/92022724/228819283-a367584d-ce4e-4b5e-b8a3-c6b801249eda.png">

Enter a name for your project

<img width="1427" alt="Capture d’écran 2023-03-30 à 12 58 09" src="https://user-images.githubusercontent.com/92022724/228819698-87ab3552-0910-444d-b8a3-86762d512e76.png">

Disable Google Analytics then click on `Create project`

<img width="1427" alt="Capture d’écran 2023-03-30 à 12 58 48" src="https://user-images.githubusercontent.com/92022724/228819947-864f03fd-1be6-4cdc-ba10-a5024ae6ad19.png">

## Build Database

Click on `Build` then select `Realtime Database`

<img width="1427" alt="Capture d’écran 2023-03-30 à 13 03 26" src="https://user-images.githubusercontent.com/92022724/228820800-ffb61ba6-6d73-4076-9551-8ad4f7ea34e9.png">

Click on `Create database`

<img width="1427" alt="Capture d’écran 2023-03-30 à 13 03 40" src="https://user-images.githubusercontent.com/92022724/228821035-f40c6039-2218-49de-83f5-992d34986632.png">

Select your time zone (url depends on it)

<img width="1427" alt="Capture d’écran 2023-03-30 à 13 03 54" src="https://user-images.githubusercontent.com/92022724/228821282-fe67e13a-b4ff-4940-9c28-52bd6787f7e2.png">

Select your default security rules

<img width="1427" alt="Capture d’écran 2023-03-30 à 13 04 31" src="https://user-images.githubusercontent.com/92022724/228821995-6526720c-b5cf-44b3-99d2-30f47e788bd5.png">

## Database Console

The console is an overview of your data, these are stored in the form of a JSON tree

<img width="1427" alt="Capture d’écran 2023-03-30 à 13 30 25" src="https://user-images.githubusercontent.com/92022724/228824267-ca5aa35d-ba52-4981-8057-e287d2955075.png">

In **red**, you have the URL of your database (need for authentication) and in **blue**: you have the content of your database.

## Database Rules

Firebase Security Rules provide robust, completely customizable protection for your data in Realtime Database.

<img width="1427" alt="Capture d’écran 2023-03-30 à 13 30 38" src="https://user-images.githubusercontent.com/92022724/228824356-ce44ec7e-476c-4aad-b5db-eead48fd6338.png">

For example, this rule allows anyone to read a data set, but restricts the ability to create or modify data at a given path to the authenticated content owner only:

```json
{
// Allow anyone to read data, but only authenticated content owners can
// make changes to their data

  "rules": {
    "some_path": {
      "$uid": {
        ".read": true,
        // or ".read": "auth.uid !== null" for only authenticated users
        ".write": "auth.uid === $uid"
      }
    }
  }
}
```

Read more about [Security Rules](https://firebase.google.com/docs/database/security/get-started).

## Next Step

- [How to configure Authentication](https://github.com/GogoVega/node-red-contrib-firebase-realtime-database/wiki/authentication)
