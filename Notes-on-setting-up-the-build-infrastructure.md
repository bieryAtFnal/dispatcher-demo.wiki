28-Aug-2020, KAB, here are some notes from yesterday.

* I followed the latest 'step-by-step' instructions [here](https://github.com/DUNE-DAQ/appfwk/wiki/Step-by-step-instructions-for-creating-your-own-DAQModule-package).
  * I didn't realize that the <code>--install</code> argument to the initial <code>./build_daq_software.sh --install</code> call is very important because it puts the ''appfwk'' build products in a place where other packages can find them.  The step-by-step instructions are pretty clear on needing to do that, so this is just a reminder.
  * new_package/*cmake.in
