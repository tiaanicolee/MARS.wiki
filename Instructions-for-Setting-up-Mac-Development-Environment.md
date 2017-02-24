To set up MARS for developing on a Mac computer, please follow these set of instructions for the development environment. Since the project uses React and Redux, I suggest downloading the React and Redux Add-on developer tools through the Chrome browser, but they are not necessary for development.    
### 1. Mars uses Node Package Manager (NPM) for managing dependencies. If you don't have Node.js and NPM on your computer, you will need to install Node and NPM comes installed with it. ###
[Download Node.js](https://nodejs.org/en/download/)  
### 2. If you do not have the MARS repo set up on your local machine, you will need to follow the instructions below. Otherwise, fetch any new code from the upstream with 'git fetch upstream' ###
To set up your MARS repo, navigate to the [MARS Github page](https://github.com/CIRDLES/MARS), and you will want to fork the project into your repositories by pushing the "Fork" button.  
If you don't already have git installed, then you can follow these instructions [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).  
In your terminal, you will need to enter the command:  
  
'git clone https://github.com/YOURUSERNAME/MARS.git'   
  
This will create a new folder in your current directory with the name "MARS" and initialize the repo.  
### 3. You will now need to link MARS native to MARS client ###
In your terminal, you will need to change directories into 'mars-client' within the 'MARS' folder. If you cloned the repo into your root directory, then you should be able to enter this command from the root:  
  
'cd MARS/mars-client'  
  
You can now run the command:  
  
'sudo npm link'  
  
and then you will need to enter your password.  
Now you need to change directories into mars-native and link the packages with these commands:  
  
'cd ../mars-native'  
  
'npm link mars-client'  
### 4. You can now run mars-native, which will open Electron for development. ###
To run mars-native, make sure you are in the 'MARS/mars-native' directory. Then you can run the next command to open the native application:  
  
'npm run start-dev-watch'  
  
Electron should open, and you should be able to see the MARS application. If you don't see the MARS homepage, you may need to wait 2 minutes for the app to build, and then you can press command+R on electron to refresh the browser.