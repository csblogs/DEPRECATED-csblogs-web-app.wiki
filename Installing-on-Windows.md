## How to set up the development environment on Windows
To start writing code you will need to set up the development environment.

#### Download MongoDB and Node.js
CS Blogs is a node.js web application so you will need the node.js runtime installed. You can install node.js for Windows, OS X or Linux by following the instructions here: [nodejs.org/download](http://nodejs.org/download/).

We use MongoDB as our database, so you will also have to install that following the instructions here: [mongodb.org/downloads](https://www.mongodb.org/downloads).

Node.js includes packages that require external tools. It is recommended you also have:

* Python ([v2.7.3](http://www.python.org/download/releases/2.7.3#download) recommended, v3.x.x is not supported)
* Windows XP/Vista/7:
	* Microsoft Visual Studio C++ 2010 ([Express](http://go.microsoft.com/?linkid=9709949) version works well)
	* For 64-bit builds of node and native modules you will also need the [Windows 7 64-bit SDK](http://www.microsoft.com/en-us/download/details.aspx?id=8279)
	* If the install fails, try uninstalling any C++ 2010 x64 & x86 Redistributable that you have installed first.
	* If you get errors that the 64-bit compilers are not installed you may also need the [compiler update for Windows SDK 7.1](http://www.microsoft.com/en-us/download/details.aspx?id=4422)
* Windows 7/8:
	* Microsoft Visual Studio C++ 2012/13 for Windows Desktop ([Express](http://go.microsoft.com/?linkid=9816758) version works well)

If you have multiple Python versions installed, then you can set npm's 'python' config key to the appropriate value:

	npm config set python /path/to/executable/python2.7

#### Fork and Clone this Repository
Fork this repository through the GitHub interface (press the fork button in the top right of the GitHub page above this readme file). Clone your fork of the repository though a command line git interface (advanced) or GUI of your choice (such as [GitHub for Windows](http://windows.github.com)).

#### Setup your Local Database
Open a terminal window if using Linux or OSX or cmd if running windows. Navigate to the directory into which you cloned this repository using the cd command.

1. Make a directory for the database data to be stored. 'md database'
* Change directory to the location monogodb was installed. Normally this will be 'C:\Program Files\MongoDB 2.6 Standard\bin'
* Start the database service, telling it the location of the database folder you just made is 'mongod --dbpath [LOCATION OF REPOSITORY]/database'
* Leave this terminal window open and launch another one

> Note: You could also add the bin directory of MongoDB to your PATH environmental variable, making it easier to launch in the future. If this variable is set, cd to the CSBlogs repo folder and enter 'mongod --dbpath database' in the command prompt to start the database service.

#### Resolve Node Dependencies and Run
Navigate to the directory into which you cloned this repository using the cd command.

1. Type 'npm install' to download and install all of the node dependencies required.
* Type 'npm start' and press enter. Something along the lines of the following will be displayed: "Website live at http://localhost:3000". Copy the localhost url and paste it into your favourite browser and you should see a completely local version of CSBlogs.com - magic.

From there, start changing code as you see fit.