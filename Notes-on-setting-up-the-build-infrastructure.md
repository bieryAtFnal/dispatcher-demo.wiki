28-Aug-2020, KAB, here are some notes from yesterday.

* I followed the latest 'step-by-step' instructions [here](https://github.com/DUNE-DAQ/appfwk/wiki/Step-by-step-instructions-for-creating-your-own-DAQModule-package).
* I didn't realize that the <code>--install</code> argument to the initial <code>./build_daq_software.sh --install</code> call is very important because it puts the ''appfwk'' build products in a place where other packages can find them.  The step-by-step instructions are pretty clear on needing to do that, so this is just a reminder.
* we need to add an instruction to copy <code>listrev/listrevConfig.cmake.in</code> to <code>&lt;package&gt;/&lt;pkgname<gt;Config.cmake.in</code> in the step-by-step instructions, otherwise, the build of a new package will fail with an error message like 'unable to find needed file, .../&lt;pkgname&gt;Config.cmake.in'
* There doesn't seem to be an option of build_daq_software.sh to build all software areas in a work area, so <code>--pkgname &lt;name*gt;</code> should be used.
