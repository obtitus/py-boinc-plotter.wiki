Python project for plotting boinc statistics and current tasks. Please see http://boinc.berkeley.edu/ for more information about boinc, command line version required for certain features.

Uses both the boinc rpc and the command line version to communicate with boinc. Does web crawling on boinc websites for further task information (valid/credits/...), statistics and badges. Please see the [features](https://code.google.com/p/py-boinc-plotter/wiki/Features) page for more information

## Motivation ##
  * Updates on request only (not continuously)
  * Tracks task state, making it easier to detect invalidated workunits. Can also plot credits/time.
  * Shows remaining time compared to deadline
  * Shows progress towards next badge level
  * Plots many of the boinc output files (job\_log, time\_stats\_log, daily\_xfer\_history, ...)
  * Command line interface to boinc preferences

# Currently supported projects #
  * worldcommunitygrid.org (badge support)
  * wuprop.boinc-af.org (badge support)
  * www.primegrid.com (badge support)
  * numberfields.asu.edu/NumberFields (badge support)
  * www.rechenkraft.net/yoyo (badge support)
  * mindmodeling.org
  * boincsimap.org/boincsimap
  * Rosetta@home: boinc.bakerlab.org
  * Climatepredication.net: climateapps2.oerc.ox.ac.uk/cpdnboinc
  * FightMalaria@home: boinc.ucd.ie/fmah/
  * POEM@HOME: boinc.fzk.de/poem/
  * NFS@Home: escatter11.fullerton.edu/nfs/
  * Einstein@home: einstein.phys.uwm.edu

Others may work, but these are the ones I have tested. Let me know how it works on other projects! Most projects running the standard boinc webpage stuff just works, but badges need custom code and older projects often needs some adjustment.

# Requirements #
This project should be viewed as pre-beta, currently being developed on a mac with python2.7. Other python versions or operating systems may require some modifications. The following libraries are used:
  * python-requests.org/
  * https://pypi.python.org/pypi/keyring
  * matplotlib, numpy (only required for plotting)
  * PIL (only for displaying badges from worldcommunitygrid)
  * beautifullSoup4 with lxml
  * appdirs

Please see the wiki for installation instructions and screenshots.

# Author #
Øystein Bjørndal