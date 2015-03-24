The motivation for T-REX was to bring goal directed control and planning down to the lowest level possible of the execution loop. While not all T-REX components -- called _reactors_ -- need to be planner based, this generally still holds and they are still abstracted as control loops relying on planning at least in the sense that they find a strategy to connect the currently known state to the goals it receive along execution. While typical layered architectures -- such as 3T -- tend to consider the planning component sitting on top of the executive and being activated only when the previous plan is required to be revised, T-REX tend to get away from this philosophy in multiple ways we try to explain intuitively here.

## Breaking down planning in more than one way

A core idea of T-REX was to get away from the monolithic view of Sense-Plan-Act as a sequence. Especially it acknowledge that situated planning cannot been done completely (i.e. all the plan with both a long tailed horizon and deep details in the atomic actions/command sequence) nor the off-line assumption that most classic planner have can be sustained in a highly dynamic world. To do so it proposes to break down the use of planning on at least two significant ways:

1. Distribute planning into multiple components -- or reactors -- that are loosely interacting 
   through a unified representation of the agent and world state
1. within each reactor give priority to execution as against the more classic design where 
   deliberation preempt execution

We are now detailing both of those details below

### Distributed decision through state abstraction

TODO: typical write up about reactor and timeline connections and the fact that a reactor's role is mostly to abstract state variables which can  then lead to the next sub-section

### Concurrent Sense-Plan-Act

TODO: write about how the design impose one reactor to allow synchronization while the reactor is planning

## A synchronous view of the world

TODO: talke about the problem of synchronization and state information propagation through the graph along with how it impact our choice to see all there actors sharing the same clock and -- for the time being -- impose all reactor to do their thing within a strict tick.


