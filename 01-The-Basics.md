To simulate the carbon dynamics of harvested wood products, users build “model definition files” around core concepts that delimit how the model components are defined and interact. Users define all aspects of models, including the spatial context, the nature of the carbon stocks, the physical state of the harvested wood product and the carbon mass involved, the event processes through which the carbon is transformed, and the temporal context of the simulation. 
This chapter outlines the six core concepts necessary to model harvested wood product carbon with the ANSE software and the fundamentals of constructing the model definition files. The chapter concludes with a typical workflow that users can employ to order their carbon modeling activities to best advantage.

# Core Modeling Concepts

The ANSE engine does not contain hard-coded values, parameters, or other detailed assumptions. A user defines a desired model following six high-level concepts: (1) space, (2) pools, (3) physical states, (4) mass, (5) flows, and (6) time.

## Space

Every ANSE model must define the spatial context within which it operates and their hierarchy. Many ANSE model components must have a spatial reference so that the system can track the movement of carbon through space.
Space is defined as a set of one or more atomic spatial units (ASUs). These spatial units are the smallest geographic entities to which model components may belong. Geographical areas represented by spatial units within a model remain constant throughout a simulation. 
The ANSE requires that each spatial unit in a user-built model conceptually represents a distinct, non-overlapping area. These units may carry a reference to records in a geographic information system (GIS) database but do not carry any information about spatial context (i.e., neighbor relationships).

## Pools

A pool is a user-defined carbon container that is each associated with a specific atomic spatial unit. Throughout a model simulation, processes move carbon mass between different pools. Carbon mass in the simulation is always within a pool. Any number of pools may reference a given spatial unit. The user can specify the maximum capacity for carbon mass within any pool.
Physical State
In ANSE user-built models, harvested wood products may be classified by assigning each to a physical state. To track the transformations of carbon through time and space, wood products are assigned different physical states at different points in time. A pool may include a mix of carbon mass in various physical states. Assigned physical states vary depending on the data and the purpose of the model. 
The ANSE software does not contain built-in physical states. Users must define all physical states to be referenced by the model. For example, one classification provided by the United Nations Framework Convention on Climate Change (2003) defines the physical states of harvested wood products as: roundwood (harvest), fuelwood and charcoal, industrial roundwood, sawnwood, wood-based panels, paper and paperboard, fibre furnish, and end-use products.

## Mass

In ANSE user-built models, a carbon mass object (CMO) represents a quantity of carbon mass of a defined physical state and age. Each carbon mass object can be moved from one pool to another and subdivided into smaller portions of mass during a simulation. Carbon mass that begins as a single entity early in a simulation can be split into numerous, widely dispersed objects by the end of a simulation. Because each carbon mass object carries information about its original ancestor, all objects created throughout a simulation can be traced back to their original definition.
Defining a carbon mass object is the only way to add carbon mass to an ANSE model simulation. ANSE simulations ensure conservation of mass; once carbon mass is introduced into a simulation, it cannot leave the simulation, although it may undergo changes as it flows through processes.
ANSE does not assign measurement units to the carbon mass. The user assigns the appropriate unit of mass for their modelling needs. The chosen unit must be applied consistently to all relevant data entries and definitions. For example, if a user defines a model in which an object is in metric tonne units of carbon, then each object introduced by the user, and all other mass-related parameters in the model definition must be in metric tonnes. 

## Flows

An event process causes carbon to flow from one pool to another. During the transition, carbon may be transformed from one physical state to another. The ANSE software describes each event process as a combination of two underlying concepts: (1) an event and (2) the transfer actions for the event. 
An ANSE event defines aggregate properties for a particular event process, including the location at which the flow is managed, the timesteps in which the flow is active in a simulation, and any maximum or target values of carbon mass for each timestep.
Each event is accompanied by a set of transfer actions that describe the source pool and the destination pool. For example, if a user creates a event process to represent lumber manufacturing, then the process event and transfer actions might instruct the ANSE system to remove carbon from a logs pool and transfer specified proportions of the carbon to lumber, pulp chips, and hog fuel pools (see Figure 1-1).

<img width="225" alt="image" src="https://github.com/user-attachments/assets/4b2f3aa7-6952-46a8-b18c-7996fe5a74de">

**Figure 1-1**.
A user-defined ANSE flow diagram. The lumber manufacturing event (yellow box) is at the core of the flow and defines its aggregate properties. Blue circles show source and destination pools of carbon mass. Transfer action specifies how carbon moves from one carbon pool to another, shown as directed arrows. Output transfers show the proportions into which the source carbon mass is split, and the resulting three physical states for the transferred carbon.

Figure 1-2 displays an example of a model with two event processes. A carbon mass object (or a portion thereof) can transfer through some or all flows during a single timestep. Implicit dependencies in the model definition file determine the order in which multiple event processes are processed. Each process can run a maximum of once every timestep. 
 
<img width="225" alt="image" src="https://github.com/user-attachments/assets/41de3716-36fd-47f7-86e1-734fe5136da6">

**Figure 1-2**. 
Two event processes linked together in a model. Within a given timestep, the Recycling and Disposal process runs first because its source pool is independent of other processes.

## Time

In ANSE user-built models, time is represented by discrete timesteps of constant duration. Users do not explicitly define units of time for models; however, users must ensure that model inputs are temporally consistent. All modelling examples and data given in this guide assume an annual timestep.
