Abstract
========
This document details the thoughts behind a refactor of RealScience.  RealScience original was built mostly in a void, with a purpose to solve a specific annoyance that I had with the stock science system in KSP.  While it was built fairly well, once exposed to other players its design started drifting and features that were never originally conceived shoehorned in.  The end result is that RealScience right now it in a very messy half-baked state.

This document attempts to take another look at the over all design of RealScience and how it might be redesigned to be cleaner, and more flexible.

Experiment Definitions
======================

The Research Unit
-----------------
The Research Unit, (RU?) is key to the overall design.  Everything is based on it.  A research unit has a size and a value, as defined by the experiment author.  The size is set based on standard data packets.  How many packets it takes to store one unit of research gives us a concept of size.  Since transmission of data packets is controlled by antenna properties in KSP, this means that larger research units that take more packets to store, will therefore transmit slower, and smaller ones will transmit faster.  In addition, the various parts used in an experiment can have a property that defines how fast they research in terms of packets per second, and that again ties into the research unit.

Additionally a research unit has value.  Usually that is science points, but it could be almost anything including reputation, funds, Phase 2 science things, or even contract goals.  By defining what the value of a single research unit is, we allow for rewards to be given as data is transmitted rather than in one lump sum at the end.

Defining the size and value of just a single unit of research allows experiments to be carried out in a variety of ways, including those that don't have clearly defined start and end points, and those that should trickle in rewards throughout the research.

**Research Unit Size**
The `researchSize` value indicates how many data packets it takes to store one research unit.

**Research Unit Value**
To define the value of a research unit, instead of a simple property, we will use a ConfigNode.  This allows for more flexibility, and will be key for example in defining differing science schools at a later date.

    researchValue
    {
        reward = science
        value = 5
        transmitValue = 0.8
        recoverValue = 0.2
    }

    researchValue
    {
        reward = contract_configurator
        value = 1
        transmitValue = 1.0
        recoverValue = 0.0
    }

Research Requirements
---------------------
Once the size and value of the research is determined, it is necessary to define how much of it the experiment requires.  Here, there are three values; the minimum required to successfully complete the experiment, the maximum allowed before the experiment auto-completes, and the queue size, which indicates how much research data is accumulated internally before an analysis & transmit cycle is initiated.  These are indicated in research units, with the properties `minimumResearch`, 'maximumResearch` and `researchQueueSize` respectively.

The Experiment Life Cycle
------------------------
Once started an experiment goes through a life cycle of sorts.  This is a continuing loop of research, analysis, and transmission.  This happens each time the research queue fills up.  The first such cycle however will not happen until the `minimumResearch` value has been reached.  Each time the transmission of research data happens, the player receives the specified rewards for the data sent in that cycle.  The cycle continues until such time as the player stops the experiment, or the `maximumResearch` amount is reached, whichever occurs first.

Note that this asynchronous cycle always happens, but if you would rather the experiment be run in a more linear, synchronous manner where the player first gathers all the research, then analyzes it, then transmits it, and then is done, you can achieve this quite easily by setting the `minimumResearch`, `maximumResearch` and `researchQueueSize` values to the same value.

A much more complete view of the system can be seen in this image, which is a diagram of the state machine used.

[![](http://i.imgur.com/CXZ8YVxh.png)](http://i.imgur.com/CXZ8YVx.png)

Research Speed
--------------
**Note** this section is still a bit up in the air while I work out details.
How fast does a player acquire research data?  This is driven by two factors; the size of the data, and the research speed of the part(s) involved in the experiment.  It may be further modified by specific conditions.  See the conditions section below.

Parts define a `researchSpeed` which indicates how many packets of data can be acquired per second.  When enough packets have been acquired to hold a single unit of research (see research size above), then that unit of research is added to the system.

Experiment Conditions
---------------------
Beyond defining the properties of the experiment, you also define under what conditions it may be researched.  After all you can't do the research just anywhere whenever you feel like it.  Research needs to be done in certain conditions, and experiment conditions let you define that.  Research data can only be acquired when all specified conditions are met.

**Failure Conditions**
Conditions can also be defined to cause failure of the experiment if met.  If an experiment is failed, then it can not be restarted.
