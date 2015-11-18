- Build noshpit app  
  ```meteor build .build --server your-domain-name```
  The Xcode app is located at *.build/ios/project/NoshPit.xcodeproj*

- Add developer to *Member Center*  
  https://developer.apple.com/membercenter/index.action#adpDev
  https://developer.apple.com/membercenter/index.action#invitations

- Add developer to *iTunes Connect*  
  https://itunesconnect.apple.com/WebObjects/iTunesConnect.woa/ra/ng/
  https://itunesconnect.apple.com/WebObjects/iTunesConnect.woa/ra/ng/users_roles

- Add user to *Xcode*
  - Xcode -> preference -> account  
    Make sure you have yourname@poeticsystems in the Apple IDs section. And you should see 'Poetic Systems LLC(Admin)' and 'your name(Free)' under the Team Name.

- Create a new app in *Itunes Connect*  
  - click + on https://itunesconnect.apple.com/WebObjects/iTunesConnect.woa/ra/ng/app
  - create a new bundle ID 

- Create a Provisioning Profiles *Member Center*  
  https://developer.apple.com/account/ios/profile/profileList.action
  NOTE: You need to select the right certificate. If you do not know which one to choose, create multiple (3) of them with different provisioning profiles. Any try one by one in the Build Settings -> Code Signing -> Provisioning Profile.

- Remove previous Provisioning Profile on the machine that relate to the app to avoid potential conflict and drama 

- Change team to Poetic Systems, LLC  
  General -> Identity -> Team

- Archive in *Xcode*  
  - Product -> Archive
  - NOTE: you can reopen it in Window -> Organizer

- Validate the archived file *Xcode*. NOTE: ***CLICK TRY AGAIN***  
  Xcode will download the provisioning profile for you.