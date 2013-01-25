The man new feature in the release is starting to use the Resource Status System for providing status information for the Storage Elements as a starting point. There are other modifications as well. Those new features that need special care when upgrading from previous versions to v6r7 are outlined below.

Resource Status System
=======================

IN order to activate the use of the ResourceStatus system to provide SE status information the following option must be defined in CS in the /Operations section using standard root Operations path::

  /<Operations>/ResourceStatus/Config/State = Active
