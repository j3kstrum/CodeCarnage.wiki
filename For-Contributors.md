# Welcome!

And thank you for contributing to CodeCarnage! This page is designed to help you become more familiar with how CodeCarnage works on a technical level. Please save this page for reference.

# Contribution Guidelines

(To fill out at a later date)

## Pull Requests

(To fill out at a later date)

## Branches

(To fill out at a later date)

## Tags

(To fill out at a later date)

## Code Review

(To fill out at a later date)

# How It Works

This section explains how CodeCarnage is structured and how it functions. After reading this section, you should be fully prepared to being working on contributing to the CodeCarnage project.

## The Basics

CodeCarnage is built entirely in Java. The graphics libraries use the Tiled framework (see also: http://mapeditor.org) and JavaFX to display graphics. As a result of using Tiled, much of the game data resembles the Tiled data structure. That is, the Game Map is composed of several different stacked layers. Each layer has tiles associated with it, each of which can be changed at any given game turn. The engine ticks away at each turn, ensuring that the entire turn's computation and data manipulation takes as close to 250 milliseconds as possible (though this number is subject to change).

### The Code

The flowchart [on the CodeCarnage website](https://www.cse.buffalo.edu/~jacobeks/codecarnage/me/codecarnage.png) gives a good idea of how CodeCarnage is structured. It serves as a wonderful reference material while working with the code base.

![CodeCarnage Source Code Flowchart](https://www.cse.buffalo.edu/~jacobeks/codecarnage/me/codecarnage.png)

### The Website

Speaking of which, we strongly recommend that you visit [the CodeCarnage website](https://www.cse.buffalo.edu/~jacobeks/codecarnage/me/contribute) for the most up-to-date information regarding the project.

## Sample Program Flow

(To fill at a later date)

## Code Details

Now that we're more familiar with the overall structure of CodeCarnage, let's dive into the more intricate details of how each section of the program works.

### The Test Package

(To fill at a later date)

### The Main Library Package

(To fill at a later date)

### The Main Resources Package

(To fill at a later date)

### The Main Java Package

(To fill at a later date)

#### The Common Package

(To fill at a later date)

#### The Utilites Package

(To fill at a later date)

#### The GUI Package

(To fill at a later date)

#### The Engine Package

(To fill at a later date)

#### The Interpreter Package

This package contains code that is used to transfer information from the GUI to the game model. 

Check.java holds a condition, ScriptCommand.java holds a list of Checks, and the 'enumerations' folder holds a number of enumerators that specify the Commands, Conditionals, Data, and Operators for Check.java and ScriptCommand.java to use. 

Check.java uses a passed-in PlayerID to determine if a condition is true, while ScriptCommand.java uses a passed-in PlayerID to modify the state of the game. The command specified in ScriptCommand.java will only execute if all elements of its Check.java List return true. 

The GameGUI.java class in the GUI package creates a List of ScriptCommand.java, each with its own list of Check.java. The list of ScriptCommand.java is accessed by the game engine in engine/core/Engine.java. There, in the method 
tick(), the engine iterates over the list of ScriptCommand.java for each player, passing in the PlayerID to ensure the correct data is modified. 

## Recommended Development Environment

(To fill at a later date)

## Building and Running the Project

(To fill at a later date)

# Next Steps

Now that you're familiar with all of the CodeCarnage software, why not [take a look at our open issues](https://github.com/j3kstrum/CodeCarnage/labels/help%20wanted) and find one that suits you? We would love your help!

# FAQ

(To fill out at a later date)

# Having Trouble?

If you're having trouble, we strongly suggest first visiting [the CodeCarnage Website](http://codecarnage.ga/me/contribute).

(To complete at a later date)