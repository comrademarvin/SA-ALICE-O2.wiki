The Online-Offline (O2) software serves as a general purpose software framework for the full computing pipeline of ALICE. A more detailed breakdown can be found in the technical design report at: [O2 TDR](https://cds.cern.ch/record/2011297).

The software can be divided into the following parts:

* [O2 Core](https://github.com/AliceO2Group/AliceO2)
* [O2 Physics](https://github.com/AliceO2Group/O2Physics) (Documentation: [O2 Physics Docs](https://aliceo2group.github.io/analysis-framework/docs/))
* [O2 DPG (simulations)](https://github.com/AliceO2Group/O2DPG) (Documentation: [O2 Sim Docs](https://aliceo2group.github.io/simulation/))
* [Quality Control](https://github.com/AliceO2Group/QualityControl)

All of the parts strictly require O2 Core to be installed as the base. It is also highly recommended to install O2 Physics, as it is needed in most cases to access and analyse data. The other parts can be selectively installed based on specific usage requirements. 

In addition to the mentioned parts, there is also the Grid and CCDB. The Grid is where all of the experimental and simulation data of the experiment is stored, and where computing jobs are managed - it can be accessed in the browser via the [MonALISA](https://alimonitor.cern.ch/) interface. The CCDB is a database and rest API that stores important information and configurations of the ALICE detector during data-taking. As an O2 user, you will not have to access the CCDB directly - only potentially in the case when doing O2 development. 