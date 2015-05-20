# GMail PGP Browser Bridge Overview

## Overview
The PGP Browser Plugin is, at it's core, a generic `NPAPI` plugin for exporting a JavaScript interface to certain PGP functions which are backed by calls to the local GnuPG binary.

That plugin is wrapped in an extension to provide browser-specific code needed such as preference panes.

The goals of this project are to provide web applications a way to ...

  * do PGP actions on behalf of the user without ever needing direct access to private keys
  * do PGP actions using the preferences the user already has set in their GnuPG settings including keyservers, local trust, etc.
  * provide PGP functionality in a way the is as secure as possible from the prospective of a security-conscious user.

# The API

The API is documented very well in `gpg.h`

# Installing

Instructions for installing can be found in `README.md`