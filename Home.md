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

## Work