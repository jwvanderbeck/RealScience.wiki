Experiments
===========
The whole point of doing science is to do science!  In order to do any science though, you must have an experiment.  This page shows how to write a config to define an experiment.

Experiment config contains two main elements.  The definition of the experiment itself, and the conditions under which the experiment can be conducted.

Experiment Definition
---------------------
The experiment definition defines what the experiment is, how it should appear to the user, how much science it gives, how long it takes, etc.

Unlike in Stock KSP, experiments in RealScience are designed to actually take time.  You need to **perform** the research, not just click a button at the right time.

Completing an experiment moves the player through three main phases:
1. Research
2. Analysis
3. Transmission

First the player needs to collect research data.  This is usually where the bulk of the time will be spent.  Research Data is an abstract concept, but represents the actual work of performing experiments and recording results.  For defining the research phase of an experiment, you have two main properties.  `requiredData` and `researchDataRate`.  The first indicates how much research data the player needs to collect, and the second indicates the rate at which it is gained.  The value is in data per second.  Research data can only be collected while the experiment conditions are valid.  Conditions will be covered later.

Once all the research data has been collected, the player needs to analyze the data.  This is really just a time wasting phase, and can be as short or long as you desire.  No resources are used during this pahse, and no conditions need be met.  The property `analysisTime` simply indicates how many seconds the player must spend analyzing the data.

Lastly, once all the data is collected, and analyzed, the final results must be transmitted back to KSC to collect the science points.  Data is transmitted just like any science experiment, and the size of the data for transmission can be defined by the `dataSize` property.