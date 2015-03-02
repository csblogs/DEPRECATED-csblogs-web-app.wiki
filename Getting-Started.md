### How to set up the development environment
To be able to develop code you will have to be able to set up the development environment.

#### Download MongoDB and Node.js
CS Blogs is a node.js web application so you will have to have the node.js runtime installed. You can install node.js for OS X, Linux or Windows by following the instructions here: [nodejs.org/download](http://nodejs.org/download/). We use MongoDB as our database, so you will also have to install that following the instructions here [mongodb.org/downloads](https://www.mongodb.org/downloads)

#### Fork and Clone this Repository
Fork this repository through the GitHub interface (press the fork button in the top right of the GitHub page above this readme file). Clone your fork of the repository though a command line git interface (advanced) or GitHub for mac or windows (Downloads: [OSX](http://mac.github.com) and [Windows](http://windows.github.com))

_Note: I recommend you install both Node.js and MonogoDB through a package manager such as [Homebrew](http://brew.sh) on OS X or apt-get on Ubuntu. (Users of other Linux systems will know their own package manager) This means that you don't have to directly edit your $PATH environmental variable or ensure all your software is up to date yourself. :-)_ 

#### Setup your Local Database
Open a terminal window if using Linux or OSX or cmd if running windows. Navigate to the directory into which you cloned this repository using the cd command.

If Linux or OS X:
* Make a directory for the database data to be stored. 'mkdir -p ./database'
* Start the Database daemon, telling it where the database folder you just made is 'mongod --dbpath ./database'
_NOTE: If you didn't install mongo through a package manager you will have to add mongod to your $PATH variable or call it using its fully qualified location instead of just mongod._
* Leave this terminal window open and launch another one

If Windows:
* Make a directory for the database data to be stored. 'md database'
* Change directory to the location monogodb was installed. Normally this will be 'C:\Program Files\MongoDB 2.6 Standard\bin'
* Start the database service, telling it the location of the database folder you just made is 'mongod --dbpath [LOCATION OF REPOSITORY]/database'
* Leave this terminal window open and launch another one

#### Resolve Node Dependencies and Run
Navigate to the directory into which you cloned this repository using the cd command.

Type 'npm install' to download and install all of the node dependencies required.

Type 'npm start' and press enter. Something along the lines of the following will be displayed: "Website live at http://localhost:3000". Copy the localhost url and paste it into your favourite browser and you should see a completely local version of CSBlogs.com -- magic.

From there, start changing code as you see fit.