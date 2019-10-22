In the room
Steve Martin, Cray
Tapasya Patki, LLNL
Kevin Pedretti, Sandia
Ryan Grant, Sandia
Natalie Bates, EEHPCWG
Todd Rosedahl, IBM

On the phone
Steven Olivier, Sandia
Sid Jana, Intel
Torsten Wilde, HPE

Ryan had agenda in PowerPoint. He'll upload it.

OpenBMC has google, ... per Todd.  Jeff said the JeffA is reviewing power part of Redfish which Todd and Steve have yet to see.

Ryan stole Todd's slides as a summary in what PowerAPI is. Ryan mentions there are three or more ways to get power. Users/developers would like one way, such as power api.
Ryan wants a concept of a job. Currently they are physical entities. 

Proposals

PowerStack Collaboration

Liquid Controls
EEHPC has a group that does LC. Now there is a meta team with all types of cooling.  LC group is part of the bigger group. There is an attempt to write a hardware for LC spec. Mostly OCP. Very specific group of people and companies. Can we use the model of power api to these devices? How to make it general enough to describe a non tree like structure (which is much of cooling hardware)? Steve said the spec is already too big for people to take on. Is this therefore the direction to go? Natalie has some use cases where with Oak Ridge, NCAR and Sandia with people doing controls of their cooling. I suggested she talk to NREL too.
Steve suggests is PA over top of the legacy control systems which Ryan likes so he doesn't have to touch the controls code.
Todd said ORNL is currently doing control via by subscription to ibm-crassd data service. Steve and Jeff said they have customers doing it as well (NERSC and NREL).  Discussion on is there value to having a standard for getting data?  Todd and Steve said nobody has asked for it yet.

PA can be both inter device communication and user front end.

Current scope of PA spec is only to system level. Cooling is a facility level.

Tapasya wants a logical view of a system not just a physical view. It is a hard problem that is coming to be needed for less tradition workflows.  See LLNL Flux.

Everywhere we see a swap able component we should ask is this a place for PA.