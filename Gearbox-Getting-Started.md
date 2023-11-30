# Gearbox Dev Getting Started

***
Theo Gillespie - Nov 30th, 2023
### Hello there young padawan!
In this tutorial, you will learn how to become a master in the mysterious ways of Gearbox (SJ3). 

We will begin by installing Gearbox locally on your machine, and getting it running correctly. Then we will implement our own web page from scratch
using Gearbox's internal libraries.

This tutorial assumes you have basic knowledge of NodeJS, HTML, CSS, and React. Each one of these prerequisites has easy and accessible online guides if you need to learn these core components of web development.

This tutorial is also much easier if you use VS Code, and there are even several extensions that can make your life even easier such as [Tailwind Support](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)

# Installation

### Gearbox
To begin, copy the most recent build of Gearbox at https://github.com/Decatur-High-GlobalDynamics/Gearbox/releases. This guide is written for the [v0.0.1](https://github.com/Decatur-High-GlobalDynamics/Gearbox/releases/tag/v0.01) release, and has been tested to make sure there are not any issues 😃.

### NodeJS
Gearbox runs in a NodeJS local environment (which is essentially a method of running JavaScript locally on a computer, instead of in a browser). There is a decent chance NodeJS is already installed on your machine, but if it is not, then install the latest LTS version here: https://nodejs.org/en/download

### MongoDB
Gearbox uses MongoDB as the core database for its operation, which is an external software. 
For local testing, it is possible to use MongoDB's online service Atlas (https://www.mongodb.com/atlas/database) which allows you to create a free personal database in the cloud. 

Personally, I prefer installing MongoDB locally on my machine and using the included tool MongoDB Compass which is a GUI that allows you to easily manually navigate and edit the database yourself- however using Atlas is entirely compatible and frankly easier.

You can download MongoDB here: https://www.mongodb.com/try/download/community

### Setup
Once everything is installed, open the downloaded repository in VS Code. In the terminal, ensure you are in the Gearbox directory and then run:

```npm ci```

This command will install all of Gearbox's dependencies and packages. This is required for Gearbox to operate correctly.
It might take a while for all the packages to install, but once they are all downloaded, we are ready to move on the next step.

# Initializing Gearbox

Gearbox is a NextJS based project. NextJS is a React framework that supports many features such as handling React in webpages, managing data and routing. NextJS is special as it a popular full-stack framework which means that


