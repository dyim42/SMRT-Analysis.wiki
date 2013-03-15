* [Introduction](#Intro)
* [Security] (#Sec)
* [Overview] (#Ov)
[[ Web Services Behavior ]]
[[ HTTP Response Codes ]]
[[ Search ]]
[[ Examples ]]
[[ Reference Service ]]
 *  [List References Function] (#P_Fetch)
[[ User Service ]]
[[ Secondary Analysis Input Service ]]
[[ Jobs Service ]]
[[ Protocol Service ]]
[[ Sample Sheet Service ]]
[[ Settings Service ]]
[[ Groups Service ]]


## <a name="Intro"></a> Introduction

This document describes the Secondary Analysis Web Services API provided by Pacific Biosciences. The API allows developers to search, submit and manage secondary analysis jobs, data, results, and user accounts.

Secondary Analysis Web Services follow the **REST** (Representational State Transfer) model for web services, and use the JSON (JavaScript Object Notation) format. The web services:

* Run as the server-side layer for managing secondary analysis jobs.
* Maintain data integrity in the secondary analysis database and file system.
* Act as a layer on top of SMRT® Pipe, the lower-level code that performs secondary analysis processing.
* Support AJAX access from web clients and can be used from the command line with wget or curl; from scripting languages (PHP, Python, PERL), and from Java and C Sharp.

The API includes functions for:
* Managing reference sequences
* Managing user accounts and passwords
* Managing groups of users
* Managing instrument output (SMRT® Cell data)
* Managing secondary analysis jobs
* Managing protocols
* Validating sample sheets
* Managing settings

The latest version of the API and this documentation are available from the PacBio® Developer’s Network at http://www.pacbiodevnet.com.

## <a name="Sec"></a> Security

* Anonymous read-only access to web services is enabled by **default**.
* Services that **create** and **modify** data require authentication.
* Authentication is enforced for administrator, scientist and technician-level access and **cannot** be disabled.
• An application setting (``restrictAccess``) in the web.xml file turns on or off authentication for all those web services **not** solely for administrators.


## <a name="Ov"></a> Overview

Secondary Analysis Web Services API:

* Run in or under a standard Linux/Apache environment, and can be accessed from Windows, Mac OS or Linux.
* Require MySQL.
* Are installed as part of the secondary analysis system, and require a one-time configuration. Any additional changes can be made using SMRT® Portal.
* Require that SMRT® Pipe be correctly configured and working.

***

For Research Use Only. Not for use in diagnostic procedures. © Copyright 2010 - 2013, Pacific Biosciences of California, Inc. All rights reserved. Information in this document is subject to change without notice. Pacific Biosciences assumes no responsibility for any errors or omissions in this document. Certain notices, terms, conditions and/or use restrictions may pertain to your use of Pacific Biosciences products and/or third party products. Please refer to the applicable Pacific Biosciences Terms and Conditions of Sale and the applicable license terms at http://www.pacificbiosciences.com/licenses.html.

Pacific Biosciences, the Pacific Biosciences logo, PacBio, SMRT and SMRTbell are trademarks of Pacific Biosciences in the United States and/or certain other countries. All other trademarks are the sole property of their respective owners.

