# Installing EGit

  1. In Eclipse, click on `help` -> `Install New Software.`
  2. Next to the "Work with" input field, click `Add`
  3. In the window that appears, enter a name for the plugin repository. It doesn't really matter, I used "egig", and copy the following URL into the Location field:
    
          http://download.eclipse.org/egit/updates

  Then click "ok".
  4. Check the box next to "Eclipse Git Team Provider", and click "Next".
  5. You may get a screen saying "Your original request has been modified." Clic Next again.
  6. Accept the license and click "Finish"
  
EGit will now be installed.

# Setting up your environment

  1. Go to `Window` -> `Show View` -> `Other...`
  2. Under Git, select "Git Repositories" and "Git Staging". You can select them both by shift-clicking. The, hig "ok".
  3. Go to `Window` -> `Customize Perspective...`, and go to the `Command Group Availability` tab.
  4. Select the checkbox next to "Git", and click "ok".

# Importing the project
  1. Go to `File` -> `Import`
  2. Under "Git", select "Projects from Git" and click "Next"
  3. Choose "Clone URI" and click "Next"
  4. in the URI field, paste the following:
  
        https://github.com/bigblind/Project-2-1.git
  
  5. Fill in your username and password for Github, and check "Store in Secure Store", and click "Next".
  6. In the Branch Selection screen, just click "Next" again. (You'll only want to clone the master branch.)
  7. You can change the location if you want to. Leaveeverything else as it is, and click "Next".
  8. Select "Import existing Eclipse project" and click "Next".
  9. Make sure that "Project-2-1" is selected, and click "Finish".