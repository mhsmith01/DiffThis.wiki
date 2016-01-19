# DiffThis Wiki
## Overview
DiffThis is a diff tool with a plugin customizable setup with meta diff information support.  Diffs are an essential part to any version control system.  DiffThis can be integrated into existing version control systems while also allowing the diff process to be more aware of the that system to make the review process more effective.  Typically diff tools only show the delta of 2 text bases files.  DiffThis is oriented around being able to cover more file types and provide a more meaningful review.

## Core
The core of DiffThis utilizes servers, displays and clients found in the plugins to create, display and apply diffs. 

### Servers
DiffThis servers must satisfy a set of roles.  It must supply the appropriate client or display to use with a source and target file.  Servers must also provide a priority to use that server for a target file. Servers will have the option to provide a source file to a chosen target file.  Servers will have the option to provide a diff file for the source and target file.  All clients and displays will from plugins will be made available for the server to use.

### Clients
DiffThis client must be able to create a diff from the source and target file provided.  A client must also be able to apply that diff file to the source file to generate the target file.  

### Displays
DiffThis displays must be able to display the diff of the source and target file provided.