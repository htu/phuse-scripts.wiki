## Introduction

Welcome to the CSS/PhUSE repository. This site hosts standard scripts for data transformations and analyses across and within a therapeutic area, as well as for exploratory analyses. Our goal is to standardize analyses and code across the industry, and to provide other examples of how our industry can build upon standardized data sets. We aim to establish this repository as the place to collaborate and share between industry and regulators.

WE use an [MIT license](https://en.wikipedia.org/wiki/MIT_License) and contributors agree to the User Agreement.

Here are the links to the working group at FDA/PhUSE:

* [Standard Script Working Group](http://www.phusewiki.org/wiki/index.php?title=Standard_Scripts)
* [User Guide](http://www.phusewiki.org/wiki/index.php?title=User_Guide_for_Standard_Script_Repository)
* [User Agreement (draft)](http://www.phusewiki.org/wiki/index.php?title=SS_15591982_1_UKGROUPS_Harmony_Individual_Contributor_License_AgreementDOC)

## Details

This site provides a collaborative development environment for scripts  for analysis and programming of clinical trials data. It was started by members of the Phuse/FDA Working Group 5. For more about this group see [working group home page](http://www.phusewiki.org/wiki/index.php?title=Standard_Scripts).

## Current Activities
The two main projects within this working group are:
* [Analysis and Display White Papers](http://www.phusewiki.org/wiki/index.php?title=WG5_Project_08) - Establish the standard analyses. 
* [Repository Content and Delivery](http://www.phusewiki.org/wiki/index.php?title=WG5_Project_02) - Deliver SAS and R scripts to produce the White Paper Analyses.

[PhUSE publish Final White Papers on their web site](http://www.phuse.eu/publications.aspx).

The working group publish scripts on this GitHub site. **Our 2016 goal** is to publish R and SAS scripts that unlock the standard analyses that the [White Paper on Central Tendency](http://www.phusewiki.org/wiki/images/4/48/CSS_WhitePaper_CentralTendency_v1.0.pdf) (**WPCT**) specifies.

While work continues on our github folder structure, the Repository Content team is working within the [whitepapers subfolder](https://github.com/phuse-org/phuse-scripts/tree/master/whitepapers). The general structure:
* [Guidance for WPCT Script Users and Contributors](https://github.com/phuse-org/phuse-scripts/blob/master/whitepapers/CentralTendency-UserGuide.txt)
* [specifications](https://github.com/phuse-org/phuse-scripts/tree/master/whitepapers/specification) - General formatting conventions, as well as detailed specifications for each Central Tendancy display.
* [WPCT](https://github.com/phuse-org/phuse-scripts/tree/master/whitepapers/WPCT) - Standard scripts for WPCT data displays, in SAS and R. Example outputs are in language-specific subfolders.
* [utilities](https://github.com/phuse-org/phuse-scripts/tree/master/whitepapers/utilities) - SAS macros that the standard scripts use for basic (generic) discovery and manipulation tasks, which should otherwise not cause distraction from the analyses that the standard scripts conduct.
* [qualification](https://github.com/phuse-org/phuse-scripts/tree/master/whitepapers/qualification) - Test plans & test scripts for the standard scripts and the components that they use. Results and artifacts of testing are in language-specific subfolders.

**Note**: Code on this site is by definition 'under development'.

## Useful Links

* [Git Workflows - "Centralized" is a good starting point](https://www.atlassian.com/git/tutorials/comparing-workflows/centralized-workflow)
* [GitHub Client](https://help.github.com/articles/set-up-git/)