
===========================
XClarity Power Driver for Ironic
===========================


This proposal adds the ability to manage power control for Lenovo 
SystemX Server via XClarity.

Problem description
===================
Lenovo XClarity is a new centralized systems management solution 
that helps administrators deliver infrastructure faster.
This solution integrates easily into Lenovo System x M5 and
X6 rack servers and the Flex System, providing automated dis-covery,
monitoring, firmware updates, configuration management,
and bare metal deployment of operating systems and hypervisors 
across multiple systems

This proposal covers support for power management interfaces using XClarity.

Proposed change
===============
Add a new XClarityPower() module that will conform to the base.PowerInterface.
Using XClarity Authentication(xclarity_ip_address, xclarity_username, xclarity_password),
specified in driver_info property of the server node to connect to target XClarity.

Lenovo XClarity also contains more advanced power management features for monitoring
and Opeartions.We are sure to taking more support for these advanced vendor
specific features later on.

Alternatives
------------
There is another Command-Line to talk to Xclarity to do Power management Opeartions,
You can see as follows: [Xclarity-command-line]


Data model impact
-----------------
None

REST API impact
---------------
None

Driver API impact
-----------------
None

Nova driver impact
------------------
None

Security impact
---------------
Xclarity admin credentials will be stored unencrypted in the Ironic DB.This will
also be visible with the driver_info of the node when a node-show is issued.


Other end user impact
---------------------
None

Scalability impact
------------------
None

Performance Impact
------------------
None

Other deployer impact
---------------------
The following driver_info fields are required:
  * ``xclarity_ip_address`` - IP address of the XClarity.
  * ``xclarity_username`` - the username for the XClarity with administrator privileges.
  * ``xclarity_password`` - the password for ``xclarity_username``
  * ``xclarity_port`` - the port to be used by the XClarity.Default value is 443.


Developer impact
----------------
None

Implementation
==============
Assignee(s)
-----------
Primary assignee:
  Brian.Hu 

Other contributors:
  None

Work Items
----------
* Add XClarityDriver conforming to base.PowerInterface
* Implement XClarityPower module features

Dependencies
============
*  This feature is targeted for Lenovo Product Servers.
*  Depends on xclarityutils library.

Testing
=======
* Unit tests: Mocking Xclarity library.
* 3rd-party CI: we would like to do it but do not have available hardware at this time.

Documentation Impact
====================
The required driver_info properties need be included in the documentation to
instruct operators how to use XClarity Driver with Ironic.

References
==========
* `Xclarity Documention <http://pic.dhe.ibm.com/infocenter/flexsys/information/index.jsp?topic=%2Fcom.lenovo.lxca.doc%2Faug_product_page.html>`_


* `XClarity Officical WebSite <http://shop.lenovo.com/us/en/systems/software/systems-management/xclarity/>`_

* `Example agent Architecture <https://8c9281d7b726ce93a4bd-63b3a98a421b1a8eb26177fc7852e719.ssl.cf5.rackcdn.com/teeth-architecture.png>`_


