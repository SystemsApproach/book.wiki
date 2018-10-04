# Status/Roadmap

## August 16, 2018

The majority of the 5e content has been uploaded to github. Doing
so required non-trivial translation from **heavily** marked-up LaTex
to markdown, so there is a chance errors have been introduced. The
initial markdown is also fairly primitive.

The initial content excludes sidebars, most of the exercises, and all
of the book's front- and back-matter. We have permission to open
source those exercises that come with solutions, but doing so is still
pending.

There are two known issues:

* NPM sometimes fails during a build. Re-running `make` fixes it. 
* Math equations do not always render correctly on an initial view.
  Reloading the page fixes it. 

This initial version is tagged `v5.0`.

## August 23, 2018

Started a `refresh` branch for a low-hanging-fruit pass. The goal is
to fix egregiously out-of-date material without spending too much
time adding new content. Minor refactoring/renaming when appropriate.
Includes minimal/placeholder subsections to be expanded later. Issues
to be revisited:

* Chapter 1: Merged into `master`on 8/27
* Chapter 2:
   * Need to expand *Access Network* section (PON, 5G)
   * Consider cutting BISYNC and 2-d parity
   * Merged into `master`on 8/24
* Chapter 3:
   * Need a major rewrite of the Implementation section (programmable forwarding pipeline)
   * Need to talk about WDM and packet/optical
   * Merged into `master` on 9/5
* Chapter 4:
   * Need to talk about cloud's impact on Internet structure (hidden backbones)
   * Need to connect the dots for MPLS and WDM
   * Need to discuss application-level approaches to dealing with mobility
   * Merged into `master` on 9/10
* Chapter 5
   * Need to add gRPC as an example RPC. Others?
   * Need to set the record straight on HTTP-based streaming (vs RTP).
   * Merged into `master` on 9/14
* Chapter 6
   * Need to add DCTCP and BBR descriptions
   * Merged into `master` on 9/21
* Chapter 7
   * Need to add more detail on adaptive streaming
   * Merged into `master` on 9/29
* Chapter 8
   * Need talk about *threats* and *trust* (maybe an intro "Issues" section)
   * Merged into `master` on 10/3
* Chapter 9
   * Created `refresh` branch on 10/3
   * Need to say something about HTTP/2
   * Need to update the REST v SOAP debate
   * Need to say something about SDN and the "control/config" half of the management problem
   * Consider describing some other management system (e.g., OpenConfig?)
   * Consider adding TOR to Overlay section



