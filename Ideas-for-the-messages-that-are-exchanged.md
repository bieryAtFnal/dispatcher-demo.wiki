
### Ideas for the messages that are exchanged

HLF Process to Dispatcher:
* request for data
  * should specify type of request?  (Trigger Record or Time Window)
  * should specify # of Trigger Records or size of Time Window?

Dispatcher to HLF Process:
* data reply
  * the reply could say 'there is no data available at the moment'
  * the reply could take one of two forms: it could return the data itself, or it could return the location(s) of the data

HLF to Dispatcher:
* filter result
  * needs to contain identifiers of the Trigger Records or Time Slices that were examined
  * needs to contain information about the result of the filtering process

Dispatcher to HLF:
* acknowledge filter result
  * not sure if we need this, but it would allow the HLF process to know that it is OK to start the process all over again (and drop whatever leftover results it had in memory)

### Ideas for messaging implementation

1. create placeholders for the message types so that they can be changed when better ideas come along?
