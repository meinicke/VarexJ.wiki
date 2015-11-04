An eclipse plug-in to visualize feature interactions with VarexJ.

Usage: additional command line parameter for VarexJ 
   +interaction= [context, composedContext, local, stack, interaction]

Generates a file called coverage.xml

This file is then used to create background colors:

![](https://github.com/meinicke/VarexJ/blob/master/CoveragePlugin/screenShots/Coverage.png)

##Ideas behind current metrics

###context
What is the context the line is executed with?

###composedContext
In which contexts is the line executed?

###local
How do local variables interact in the method?

###stack
How do variables interact on the stack?

###interaction
How are interactions on data introduced?


## Project Explorer
The project explorer has highlighting as well to easily identify files with interactions.

<img align="center" src="https://github.com/meinicke/VarexJ/wiki/images/coverageExplorer.PNG">