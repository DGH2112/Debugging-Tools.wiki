# Debugging Tools

## Overview

The is a RAD Studio IDE plug-in that contains a small collection of useful debugging tools for the RAD Studio IDE. It provides keyboard access to enabled/disable breakpoints and the breakpoint editor dialogue. This tool also incorporates the [Debug with CodeSite](https://github.com/DGH2112/Debug-with-CodeSite) functionality which allows you to right-click on an identifier/expression in the code editor and add a breakpoint containing a CodeSite.Send() evaluation expression which then sends a message via CodeSite during debugging.

This is a useful technique for debugging code you cannot or should not alter like the RTL/VCL.

The idea behind this comes from my post *Debugging RTL/VCL Code with CodeSite* and Stefan Glienke asking if it could be done through an OTA plug-in.

## Options

There are a few options for the plug-in as shown below.

![](https://github.com/DGH2112/Debugging-Tools/blob/Development/Images/DebugWithCodeSiteOptions.png)

#GOT HERE EDITING#

These options are as follows:

* A message temple that should contain a least 1 %s to be replaced. Each occurrence of %s will be replaced with the identifier.
* Check that CodeSiteLogging is in the DPR/DPK unit list;
* Check that the project has Debugging DCUs checked;
* Check that CodeSite path is in the library (this is current unimplemented due to issues getting the information from the IDE);
* Log the Result of the CodeSite breakpoint to the event log;
* Break at the CodeSite breakpoint;
* Edit the breakpoint after it's added.

## Usage

The usage is hopefully simple. You can either place the cursor over an identifier and that identifier (including any simple qualification) will be added to the breakpoint or you can select some text and that will be added to the breakpoint (updated with version 1.1).

![](https://github.com/DGH2112/Debugging-Tools/blob/Development/Images/DebugWithCodeSiteBreakpoint.png)

As you should be able to see above the selected identifier is added to both the CodeSite.Send() label and the variable as the template contained 2 %s (default).
