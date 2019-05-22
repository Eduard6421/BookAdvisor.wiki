# Android Documentation

Android Application

The android application was designed as a front-end (presentation) solution for our AI modules.

The application is compatible with all the android versions since SDK 23 (Android 6.0 - Marshmallow) up to SDK 28 (Android 9.0 - Pie)

The application was designed with a green-grey/black-silver/white color palette, which offers a modern and cozy look.

The application offers the following features to the users:
- Create a new account
- Secured login to our server (also remember login credentials)
- Customise and maintain your own books library
- Create your personalised reading lists and share them with other people with same interest
- Search a vast set of books by name or author
- Find books by a certain category / tag (up to 40 choices)
- Get a set of recommended books based on your preferences
- Upload the cover of a book (by taking a picture of it with your phone camera or selecting an existing photo from your gallery or drive) and find the wanted book in our app
- View a book and add reviews to it, also read reviews from other users
- Customise your own profile
- View other people's profile
- Find other users and follow them
- Live chat with other users

Most of functionality is assured by our server which is responsible for saving the data sent by the app and resend it in a suitable format when requested. The connection with the server is established through the retrofit library and each session is secured by token-based requests.
The live chat functionality is achieved using Google Firebase Database.

The application is structured using the Model-View-Controller architecture.
The models are sent between the server and the app by json serialization.
The views are represented by classic android .xml files.
Controllers connect models and views together with the help of custom adapters.

All the auxiliary libraries are integrated using Gradle.
List of libraries / third party software used in the application:
- Retrofit -> networking
- Google Gson -> json serialization and deserialization
- Glide -> image loading
- ImageCropper -> take photos / choose files from device
- Google Firebase -> live messaging