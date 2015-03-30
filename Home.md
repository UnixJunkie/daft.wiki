Welcome to the daft wiki!

## Semantics of the DAFT CLI commands

### ls

query the state of the system (list of files, list and placement of chunks)

### put

add a file into the system

### get

retrieve a file from the system

### cat

catenate several files into one

### quit

stop the system

## architecture

client, metadata server, repositories

## Implementation

### put

put adds a file in the system, meaning that it distributes them between the repositories.

The client cuts the file into chunks and distributes the chunks between repositories. It is somehow equivalent to a scatter operation. 

In the same time, it gives localization information to the metadata server.