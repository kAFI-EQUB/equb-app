# KAFI EQUB app (installable PWA)
1. console.firebase.google.com -> Add project -> add a Web app; copy its config into CFG in index.html.
2. Build -> Authentication -> enable Phone. Add your domain under Authorized domains. (Add test numbers while testing; real SMS to Ethiopia may need billing on.)
3. Build -> Firestore Database -> create.
4. Put YOUR admin phone (+251...) in CFG.admin in index.html AND in firestore.rules.
5. npm i -g firebase-tools; firebase login; firebase init (use existing files); firebase deploy.
6. Open the hosting URL on Android Chrome -> Add to Home screen. For an APK/Play Store: pwabuilder.com with the URL.
Members: admin adds them using their +251 phone; they log in by SMS code and see their own balance.
