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
It includes the quick reference document.

## Does it works?
Use the Seeker Warmup command to launch a Seeker Debugging session, and try launching queries.
Go to world menu 'Library' and click on 'Seeker Warmup'.

## How to debug with Seeker

Seeker is an StDebugger extension that enables time traveling functionalities and the usage of Time Traveling Queries.
Whenever StDebugger 

### 1. Debugging a TestCase with Seeker

### 2. Debugging from Playground (Or most code presenters)

### 3. Programmatically opening a Seeker Debug Session.

## Writing your own Queries.

``` smalltalk
executeQueryIn: aSeekerDebugger
|query|
"Lists the variable name for all the assignments of an execution."
query := Query from: seeker programStates
 select: [:state| state node isAssignment] 
 collect: [:state| New with: {
		(#bytecodeIndex -> state bytecodeIndex) "Mandatory field".
		(#varName -> state node variable variable name).
		}]
.
seeker ui showResult: query asSeekerResultsCollection  
``` smalltalk