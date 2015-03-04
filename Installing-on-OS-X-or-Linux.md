## How to set up the development environment on OS X or Linux
To start writing code you will need to set up the development environment.

#### Download MongoDB and Node.js
CS Blogs is a node.js web application so you will need the node.js runtime installed. You can install node.js by following the instructions here: [nodejs.org/download](http://nodejs.org/download/).

We use MongoDB as our database, so you will also have to install that following the instructions here: [mongodb.org/downloads](https://www.mongodb.org/downloads).

>Note: I recommend you install both Node.js and MonogoDB through a package manager such as [Homebrew](http://brew.sh) on OS X or apt-get on Ubuntu. (Users of other Linux systems will know their own package manager) This means that you don't have to directly edit your $PATH environmental variable or ensure all your software is up-to-date yourself :)

#### Fork and Clone this Repository
Fork this repository through the GitHub interface (press the fork button in the top right of the GitHub page above this readme file). Clone your fork of the repository though a command line git interface (advanced) or GUI of your choice (such as [GitHub for Mac](http://mac.github.com)).

#### Setup your Local Database
Open a terminal window if using Linux or OSX or cmd if running windows. Navigate to the directory into which you cloned this repository using the cd command.

1. Make a directory for the database data to be stored. 'mkdir -p ./database'
* Start the Database daemon, telling it where the database folder you just made is 'mongod --dbpath ./database'
* Leave this terminal window open and launch a new one

> Note: If you didn't install mongo through a package manager you will have to add mongod to your $PATH variable or call it using its fully qualified location instead of just mongod.

#### Resolve Node Dependencies and Run
Navigate to the directory into which you cloned this repository using the 'cd' command.

1. Type 'npm install' to download and install all of the node dependencies required.
* Type 'npm start' and press enter. Something along the lines of the following will be displayed: "Website live at http://localhost:3000". Copy the localhost url and paste it into your favourite browser and you should see a completely local version of CSBlogs.com - magic.

From there, start changing code as you see fit.