Agenda
* Power API and Redfish BoF at SC – HPC Power Stack is also planning a BoF
* IGSC Workshop meeting possibility
* Discussion on API additions that came out of HPC Power Stack meeting
* Real-time statistics proposal progress/discussion
* Any other business

Attendees
* Jeff Hanson, HPE
* Tapasya
* Steve Martin, Cray
* Sid Jana, Intel
* Ryan Grant, SNL
* Matt Kappel, Cray
* Ram , Intel
* Andrew Young, SNL
* Barry Rountree, LLNL
* Todd Rosendahl, IBM
* Aniruddha Marathe, LLNL
* Steve Leak, NERSC
* Jim Laros, SNL

Meetings 
IGSC workshop - October 22nd in Pittsburgh https://www.igscc.org/ More details will be sent when they are available. Proposal was for full day workshop, half day papers, half day power api.

SC BoF submissions are due soon. Plan is to have PowerAPI BoF. Sid is leading PowerStack submission (I think). Ryan wants to be sure to be not combined with Power Stack as we are different. Ryan is looking for people to add content. Ryan/Natalie asked Todd if he'd present on PA and Redfish.

HPC Power Stack meeting before ISC 2018. Ryan presented material. Full end to end power management integrated in scheduler. See attached powerpoint. Has some interfaces that are not in Power API that we should consider.
Sid - Power Stack team is planning on having a working group on layers of stack. With calls. Steve M. asked about scheduling. Sid said there will be more news soon on number of working groups.

Matt - real time statistics discussion. See attached presentation. Proposes create a new wildcard statistic which requires some changes to existing get function. Small group at last meeting favored new functions and deprecate existing ones. How can we tell the implementation that there is a this deprecation?
Todd asked how do we add (when it is new)? Ryan said yes there is a major/minor version number to be queried. But there is not a way to query for what is supported. SteveM questioned on a deprecation methodology (how long deprecated functions live). He liked the warning. Ryan is good with fast moving (deprecation on major release). Suggests new chapter in spec to list deprecated functions. Andrew asked about prior art. Ryan said in MPI there is a new section of deprecated stuff. Ryan commented because MPI is slower they may take 5 years to leave. C++ hung around a long time, for example. Ryan would like an automated death timer.  Andrew was okay with faster moving. SteveM as Barry about structure of document. Barry said document can support either. And agrees with more aggressive deprecation. Matt will write something up and send to Barry for review, mid August. 

Ryan can give a demo of the current ticket workflow. Matt would like it to be recorded. Ryan will do that and make it available on YouTube.

Matt asked for feedback on the names. Ryan was wondering if the names could be kept and the number of inputs just change. Matt said that would work. SteveM asked does this even work in C? Function prototype changes (number of arguments). Hence this change would break. Use #ifdef major,minor to get to it?  We will move discussion to mailing list

Natalie asked about BoF - wants PowerAPI and Redfish together in a discussion. Todd said HPE's Redfish implementation exists. Is there a reason to have more discussion? Natalie asked in their a concern between the two initiatives. Todd wants convergence. Use redfish for most things. And under the covers use Power API. Todd sees no convergence but they don't fight so both can be used without issue. SteveM also sees no convergence. HPE implementation showed layering. Natalie said there is a workshop at SC on telemtry. Jim - Redfish goal is broader than Power API so what is the point of the BoF? SteveM only overlap in the out of band range. Natalie - are we driving to convergence with the two initiatives. Andrew there is value in asking the community but Natalie points out that we need to have experts in both PowerAPI and Redfish. SteveM - who is driving the telemetry addition to Redfish? Todd is no longer on the redfish group so he doesn't know. Jeff Hanson to ask if Jeff A will be coming to SC.