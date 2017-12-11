# Welcome to the CAnadian Surface Prediction ARchive (CaSPAr) Wiki & Developer Guide!

## Introduction
This documentation is designed to be a living technical document with relation to the development of the CaSPAr archive and web-portal. The main flowchart can be found in Figure 1 where each of the three main systems associated with CaSPAr are represented by different colors. Figure 1 shows the main processes involved in the development of the portal with each box in the flowchart have an associated functional number referring to a particular place in the documentation. Processes running on MSC Pegasus are given the P# designation where the number indicates the general order of operations. Processes labelled B# occur on the [Backend](https://github.com/kckornelsen/CaSPAr/wiki/Backend) storage/compute cluster, processes labelled  C# occur on the Compute Canada Cloud VM dedicated to the CaSPAr Portal and processes labelled Cat# are special processes run independently and are responsible for cataloging data and updating the catalog.

[[images/Flowchart.png|alt=CaSPArFlowChart]]

Each of these processes will have a dedicated section in the documentation with detailed technical information or specifications on implementation. It should be noted that as much as possible all scripts, codes and files should be thoroughly and well commented and self-describing. Therefore, it is not necessary to detail the implementation of specific codes, but only outline how they fit together and communicate with other processes. 

