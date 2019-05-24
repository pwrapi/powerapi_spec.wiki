# Attendees
* Ryan Grant, SNL
* Jeff Hanson, HPE
* Sid Jana, Intel
* Barry Rountree, LLNL
* Steve Martin, Cray
* Matt Kappel, Cray
* Todd Rosedahl, IBM
* Jaymin, Intel

# Topics
Did people read the 0.9 version?

Barry had comments for 1.0 version. He is working on a book with [person at Intel] that has revealed actual the way things work. Standard says you can get/set a pstate but really it's a tristate. He wants to incorporate these changes into the standard but they are really Intel specific. He wants to incorporate these into an extension. Steve says yes the way Intel does thing were known to the Sandia spec writers.  He felt we didn't want to make it so specific. Steve suggests we survey vendors to make portable when there are different implementations. For fine grained you might have to be non portable. Ryan would like to see a description via metadata. Possibly more levels in the hierarchy of board level for example. Ryan says the spec does Arm, older Intel. Does spec apply completely to Power PC? Todd said it can be close. [Todd will need fix this up]. There is a stop state concept which allows more cores to run faster/hotter. In a general 50% utilized work load the processors can by run at highest turbo. Ryan is quite interested. Barry's work will give us more knowledge. Ryan would like to see a classification scheme.  Everyone wanted to be part of the taxonomy. Steve said we should consider accelerators too. Ryan will try to set this up. Sid reminds that at the Power Stack face to face there will be more people from vendors to provide details.

Sid said he created a small PR for two typos.  Diff was bigger from Ryan editing changelog.  Ryan accepts the PR.

Vote -
LLNL votes yes
Intel votes yes
Cray votes yes
IBM votes yes
HPE votes yes
SNL votes yes

Spec 0.9 is approved.