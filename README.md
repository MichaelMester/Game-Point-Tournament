# Game point

A Hebrew sign-in and registration page for table tennis tournaments. Users sign in with Google, and registration details are stored in Firestore.

## Firebase setup

1. The web app is configured for the `gamepointtournament` project. Open that project in the [Firebase Console](https://console.firebase.google.com/).
2. Under **Authentication → Sign-in method**, enable **Google** and complete the required consent screen settings.
3. Create a **Cloud Firestore** database if it does not already exist. On the **Rules** tab, copy and publish the contents of `firestore.rules`. If the database already has rules for other collections, merge the rules carefully instead of replacing them.
4. Under **Authentication → Settings → Authorized domains**, add the domain where the site will run. To test locally, also add `localhost` if it is not already listed.
5. Serve the folder using a local HTTP server or web hosting, and open the address in a browser. Do not open the file directly using the `file://` protocol.

To run locally in VS Code, install Python with the Windows `py` launcher, then press **F5** or select **Run and Debug**. VS Code starts a local server on port 8765 and opens the application in your default browser. This configuration does not attach the JavaScript debugger to the browser. Stop the **Start local server** terminal task when you no longer need it.

New users must enter all required details and sign in with Google. Users who sign in without an existing profile will be asked to complete their details. Firestore rules allow each user to read and write only their own profile.

## Tournaments

After signing in, users can view upcoming tournaments, see numbered player lists with player names and scores, sort players by clicking the name or score column headers, register themselves, and cancel their own registrations. Create tournament documents in the `tournament_reg` collection through the Firebase Console. Each document must contain:

- `name`: a non-empty tournament name (string).
- `date`: a valid date string in `YYYY-MM-DD` format, or a Firestore Timestamp.
- `players_list`: an array, initially empty. Each player object contains `uid`, `fullName`, `phone`, `age`, and `score`. The score is copied from a matching name in `players/all_players`'s `players` array; if no match (or no score) exists, it is stored as an empty string.

The app reads the `players/all_players` document and uses only the matching player's `score`; other fields are not copied into the tournament player entry. This document is readable by signed-in users. Tournament documents are also readable by signed-in users, so phone numbers in `players_list` are visible to signed-in users.

Publish the updated `firestore.rules` before using tournament registration or cancellation. These rules allow signed-in players to read tournaments and player rankings, add their own details to `players_list`, and remove their own entry; tournament creation and other changes must be done through an administrator using the Firebase Console.
