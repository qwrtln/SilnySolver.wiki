\<This article is a stub\>

## Features
* trace objects - one for each component
* trace levels  - error, allocation/deallocation, computation etc
* macro based
* trace activation should not require rebuilding the project
* trace activation in makefile or as a system variable 
* console or logfile output

##Usage
TRACE(\<object\>, \<level\>, \<text\>, [variables to print])

##Activating traces
Traces can be activated via make. The current command is:

make TRACE_FLAGS=-DACT_TRACE_ALL

or with specifying trace level:

make TRACE_FLAGS=-DACT_TRACE_ALL TRACE_LEVEL=-DACT_TRACELEVEL=0

### Trace objects
TRACE_ALL  - all trace objects

## Libraries we can use
http://stahlworks.com/dev/index.php?tool=mtk