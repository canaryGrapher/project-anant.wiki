# Installing the project on your local system/network
In order to run this application on your local system, you'll need to fulfill a few requirements. 

## Requirements
* Your system should have [node.js](https://nodejs.org/en/) installed. This application was made using v14.18.1, but the current LTS version should work. 
* You should have [Node Package Manager](https://www.npmjs.com/)(npm) installed. This is usually installed along with node.js, and you won't have to install it manually. This application was made using v6.14.15 but it should work with any v6.x.x installation. You can also use [PNPm](https://pnpm.io/) or [Yarn](https://yarnpkg.com/) if you wish. 
* For database, if you are using a cloud-hosted MongoDB instance, there is no setup required, but if you are going with the local instance, you should install [MongoDB Community Server](https://www.mongodb.com/try/download/community?tck=docs_server) and [MongoDB Compass](https://www.mongodb.com/try/download/compass)(optional) if you want to view data on your database through a graphical interface. 

That's all you need to run the application on your system. Next, we move on to package installations for the project. 

## Package installation
All system binaries were installed in the previous step, but you still need to install the packages required by the project. But before that, you need to install the files for the application. These can be downloaded from the button below. 

[![586abf6db6fc1117b60b2753](https://img.shields.io/badge/Download%20now-55FF55?style=for-the-badge)](https://github.com/canaryGrapher/project-anant.git)

The button above would download you a ZIP file containing the code for the frontend web application. You'll need to unzip it and move it to the desired location on your disk.
Now, open the downloaded folder in your terminal/command prompt and enter the command `npm install`. or if you are using _Yarn_ or _PNPm_, you can change the command accordingly. 

![image](https://user-images.githubusercontent.com/27415791/173484380-bc769559-d3b7-4058-ba9c-e3d71d47973f.png)

This will take a while, so sit back and relax. After this is done, there are chances that you might encounter some dependency vulnerability alerts, but it is advisable to leave them as it is unless you know what you are doing. That's it. Your web application is installed. 

## Setting up the environment files
Refer [Setting up the environment variables](https://github.com/canaryGrapher/project-anant/wiki/Setting-up-the-environment-variables) for this step. 

## Starting the application
To start your application, type `npm run dev` and your application will be accessible on http://localhost:3000 on you browser.

## Backend installation
Keep in mind that this is only the frontend of the application and you'll need to install that [backend files](https://github.com/canaryGrapher/project-anant-backend) too, if you haven't already done that. 
