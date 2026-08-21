# Tablemaker
## Overview
The DQ Framework provides a useful family of tools for acquiring derived data in Run 3 - especially for Muon analysis.
These are all called table-makers, these are extremely configurable and are meant to allow you to skim the large datasets down to only the useful components for your analysis - which are referred to as reduced tables.

This does not mean that it is simple to use, unfortunately...

As always see the [latest analysis tutorial](https://indico.cern.ch/event/1574136/timetable/#b-629953-pwg-dq-pwg-dq-tutoria), specifically and [PWG-DQ documentation](https://aliceo2group.github.io/analysis-framework/docs/advanced-specifics/pwgdq.html) for up to date information.
For fancy configuration see [here](https://indico.cern.ch/event/1511899/contributions/6362558/attachments/3009956/5307127/IArsene_O2DQ_2025Feb6.pdf), you can configure via JSON your own:
* Cuts
* MCSignal definitions
* Histograms
All via JSON added to the configuration of the task on hyperloop