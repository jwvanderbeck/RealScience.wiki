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
The `packetSize` value indicates how many data packets it takes to store one research unit.

**Research Unit Value**
To define the value of a research unit, instead of a simple property, we will use a ConfigNode.  This allows for more flexibility, and will be key for example in defining differing science schools at a later date.

    researchValue
    {
        reward = science
        transmitValue = 0.8
        recoverValue = 0.2
    }

    researchValue
    {
        reward = contract_configurator
        transmitValue = 1.0
        recoverValue = 0.0