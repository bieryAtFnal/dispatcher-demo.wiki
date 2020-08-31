[Slides from 27-Aug-2020 with initial notes](https://github.com/bieryAtFnal/dispatcher-demo/files/5138223/PackagerDemo_Aug2020.pdf) (these are stored in the Dispatcher Demo Issue [#1])

[[Notes from setting up the build infrastructure|Notes on setting up the build infrastructure]]

[[Ideas for the messages that are exchanged|Ideas for the messages that are exchanged]] - more relevant to the Dispatcher demo than the DataPackager demo, so these probably don't need to be looked at until later.

[[Ideas for reading and writing data|Ideas for reading and writing data]]

[[Ideas for a data container|Ideas for a data container]] - may not be needed initially

Topics to be discussed:
* Storage-related:
  * 'key'ing the data elements 
    * I wonder if it makes sense to model any sort of data store that we come up with as a key-value store.  With HDF5, the 'key' could help direct the code to the appropriate file (with the run number, for example), and the key could direct us to the Groups and DataSet within the file.
    * it would be good to talk through the possible quantities that might (or should) be part of the key
    * talk with Adam A.A. and other stakeholders
  * ideas on the behavior of the DataPackager logic
    * talk with stakeholders
* Storage- or common-libraries-related (if these are common-libraries-related, then the approach here might simply be to describe the need and request a solution that meets the need)
  * the general-purpose 'data store' interface
    * probably the best way to start the conversation is to describe what I've realized so far are the needs.  Whatever placeholder code that I come up with may just confuse things.
    * talk with the central libraries team
    * [reminder: container that could be used for both writing and reading?]
  * whether or not to support dynamic creation of the underlying Data Storage code initially
    * and, if dynamic, whether to use a model more like loading DAQModules or instantiating Queues (I suspect the former)
    * again, it will probably be best to simply describe the characteristics of what is desired in regards to instantiating the (initial) HDF5 implementation, rather than looking at any placeholder code.
    * talk with the central libraries team

Dumb question: is there a recommendation for where to define methods (where to put method bodies).  It seems that we have a couple of different examples, so maybe this is allowed to vary.