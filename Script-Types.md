# Script Types
I have divided the scripts I use in 4 different categories:
* Managers
* Classes
* Handles
* Utils

This has been done to make it easier to find what your searching for. Here is explanation why a script falls under s specific script type.

## Managers
Manager scripts are monobehaviors that are assigned to a single object. They often have an instance within them to make them easy accessible from other scripts and will not destroy on load.

## Classes
Classes are no monobehaviors. They have to be referenced from another script and they purely handle data and the logic with that data. 

## Handles
Handler scripts are monobehaviors that are often assigned to multiple object and often process the data a manager provides them. A localization manager and handler for example.

## Utils
Utils are no monobehaviors and hold no data. It is for easily accessible functions.   