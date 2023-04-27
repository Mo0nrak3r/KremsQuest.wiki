# Tutorials
## Google ARCore
[Google ARCore Setup](https://developers.google.com/ar/develop/unity-arf/getting-started-ar-foundation) 

[Google Geospatial](https://developers.google.com/ar/develop/unity-arf/geospatial/enable-android)

## GitHub User Token generation
1. Click your user icon in the top right corner
2. Settings
3. Scroll down all the way until you see "<> Developer Settings" appear in the list on the very left
4. Click it and select "Personal Access Tokens" on the very left
5. Select Tokens (classic)
6. Click "Generate New Token" in the top right
7. Choose "Generate New Token (classic)
8. Enter a name / note and select at least all the repo and the workflow scope. The expiring time should bewe choosen according to the project. after that time, your token is not valid anymore and you need to generate a new one
9. Finish with "Generate Token" on the bottom of the page
10. Copy the token to your clipboard. It will not be shown to you again!! 

## Git Credentials helper
Whenever you try to push code to GitHub using Git, the command line interface will askk for your username and password.
Instead of a password, you need to give your personal access token.
Since we do not want to enter the token every time, we can use Windows credentials manager:
in the command line interface, type in

`git config --global credential.helper manager`

It will open a propt that asks you for your token the next time you push or pull something from GitHub.
From now on, it remembers the token and you do not need to enter it anymore.
