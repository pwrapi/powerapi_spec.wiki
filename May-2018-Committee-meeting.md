May 4, 2018
Here is the agenda for today's Power API Committee Meeting at 9AM Pacific:

1. Specification – one ticket (#3) to discuss, see https://github.com/pwrapi/powerapi_spec/pulls/ 
1. Update from HPE on SLURM and discussion of Resource Managers and interoperability with Power API and potential API interfaces
1. AOB

Attendees
```
Ryan Grant, SNL
Jeff Hanson, HPE
Sid Jana, Intel
Steve Martin, Cray
Matt Kappel, Cray
Ram , Intel
Barry Rountree, LLNL
Kevin Ped, SNL
Andrew , SNL
Todd , IBM
Steve , NERSC
```

General updates - moving forward on the spec. Please submit new tickets, especially Cray with reporting. Steve asked in this was the statistics stuff. Ryan and Cray will work it up.
Discussion on pull request #3
Ryan explains it came from using power api on application. Function was difficult to use. Without a failure the return would be a success or a warning that the buffer wasn't long enough. Led to a guessing game for how long the buffer is. Proposal is fix this. User is told what to allocate to avoid the guessing game. Barry asked is there ever a situation where the user would want a truncated name. Steve M thought it might be in an interface with limited space. Barry would rather have the interface truncate rather then power api. Barry what if I pass in just a pointer and have the library do the allocation. User has to free later. Steve M said pointer makes it ugly as the library has to have frees for where it allocates. Ryan said the spec was trying to allow more language bindings. Barry said it seems weird that you are passing in a buffer without knowing how big it would have to be. So add another function to get the size. Steve M gave more details on the idea. No existing code has to change. Barry can we have both? Kevin recalled some complexity. Steve M thought the meta data functions could give length. Kevin thought that might be true and will go look. Ryan said Lee (from SNL) said the current method leads to a lot of extra code. Ryan thinks extra function in Barry's idea will give Lee what he wants. Maybe get rid of the warning because a correctly sized buffer will be used.
Note - warnings are > 0 as the return code. Failure is -1. Kevin writes "I don't think there's any way to get the object name length via metadata currently". Ryan asked are you sure. Kevin explored some more live in the source code. He says a metadata item would need to be added. He likes the new function idea better. Steve M is this the only place or is this just the first one to annoy. Kevin thinks this might be the only place and will look.
Ryan said should we keep the warning. Matt wants to leave the warning on the basis of getting more information. Steve M wants to leave existing code working.  Ryan will prototype new function for review on next meeting.

We (HPE) presented the power api design for SLURM. Jeff asked whom from Cray talked to SchedMD. It was Steve M. He says that the Capmc model might be usable as is for interface to power api calls. There is a defined RESTful api already. Make a full power api backend as a prototype. Ryan said HPE might want to state more strongly that we are looking for SLURM api stability. 