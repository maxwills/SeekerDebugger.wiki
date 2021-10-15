Welcome to the SeekerDebugger wiki!

Examples, and documentation goes here. At the moment, there is only content related to the "Seeker(Pre-alpha) in Moose Installation Workshop".

# Seeker in Moose Installation

## Installing Seeker.
Begin by executing the following code in a Playground of a Moose 9 image.

``` smalltalk
Metacello new
    baseline: 'Seeker';
    repository: 'github://maxwills/SeekerDebugger:main';
    load.
    
#SeekerInstallHelpers asClass install.
```

You should have a look at the readme in [Seeker main repository](https://github.com/maxwills/SeekerDebugger/).

## How to debug with Seeker

Seeker is an StDebugger extension that enables time traveling functionalities and the usage of Time Traveling Queries.
Whenever StDebugger 

### 1. Debugging a TestCase with Seeker

### 2. Debugging from Playground (Or most code presenters)

### 3. Programmatically opening a Seeker Debug Session.
