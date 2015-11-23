
# Architecture

![](http://cloud.lemavri.com/index.php/apps/files_sharing/ajax/publicpreview.php?x=3360&y=1902&a=true&file=Components.png&t=GebgCZj1Nd5HcX6&scalingup=0)

## NET

NET takes care of querying the server for instructions and notifying back to it the status of the execution of the commands received.

## PERSISTENCE

PERSISTENCE, as the name indicates, persists commands in memory to continue its execution the next time the Prey agent boots.

## CONFIG

CONFIG reads and writes the config file.

## TRIGGERS
TRIGGERS are basically listeners that, once a condition is satisfied, command the CORE to execute a specific action.

## CMD
CMD it's an interface that allow someone or something to interact with the Prey agent.

## CORE
CORE coordinates the interaction of all the other components.