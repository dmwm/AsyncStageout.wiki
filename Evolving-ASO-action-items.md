this page combines the other 3 written as summary of discussions at CERN:
- https://github.com/dmwm/AsyncStageout/wiki/ASO-list-for-2016
- https://github.com/dmwm/AsyncStageout/wiki/Summary-of-Feb.-4-discussion
- https://github.com/dmwm/AsyncStageout/wiki/Summary-of-March.-8-discussion

Differently from those, this page is expected to reflect a list of Action Items which evolves including their status. Since most of those action items can't be captured as GIT issues.

**LAST UPDATED ON APRIL 12, 2016**

**Legend:  D: Done  - PP: PostPoned - IP: InProgress - TD: ToDO - U: Urgent**

# ACTION ITEMS
1. **D** Handle more then 100 users *Hassen?*

      Fixed and tested here: https://github.com/dmwm/AsyncStageout/issues/4426
      
1. **PP** enable users to kill xfers via Crab (i.e. crab kill also kills xfers) *Diego*

      Need a brand new ASO component. Postpone until it is clear that we go for Oracle.
1. **D** finalize detailed plan for ASO rotation *Diego*

      Done. Rotate every month at the time cmsweb is updated.
1. **D** optimize grouping of views *Diego*

      Done. ftc_cp view split in production on Apr 12. No reason yet to do more.
1. **IP** move to Erlang for everything *Diego*

     Erlang in test for ftc_cp view, could deploy in May. Increasing the size of the db the erlang view is gradually becoming better than java. Testing on the asynctransfer1 clone from production on Diego C. private VM, the time required for a rebuild is 12 min (erlang) vs 20min (java)

1. **PP** multiple FTS servers: server should be a property of the transfer, not of the ASO instance *Justas*
    
     Postponed until we are well along on the migration to Oracle.
1. **D** CRAB should be able to throttle load on slow channels by killing/holding/slowing DAGs *Marco*

     No way we can do this this year.
1. **IP** session reuse *Diego*

    There is a patch ready. Will go in production in May deployment. Will also require a change ftcp_all view.
1. **D** more/better monitoring ?

    Done. we are happy with new Kibana page. But we should add back Justas scripts which give detail of transfers to xfer time summarised per day.
1. **D** automatic/easytodo/forced merge jobs ? Avoid having to deal with zilions of small files :-(

    Not in 2016.
1. **TD** CRAB to check stageout OK even before resubmit (now only before submit) *Justas*

    *what's the status?* 
1. **TD** black list of banned stageout location from SSB, not configuration ? Is it needed once we have the two above ?

    *what's the status?* Is this worth to keep ? Could someone realistically maintain such a list ? How much are we suffering ?
1. **D** Define operational cost of running 4 instances of ASO (1 is marginal, Stefano says he'd feel better with 3 active and one draining at any time). So we start with 2 next week and see

   Done. We converged on 3 instanced with http group.
1. **D** tell management of our troubles and ask for help (done by stefano after the meeting)

    Done. Let's cancel, ok ?
1. **D** That is a hand-made BigCouch, what's happened/happening to BigCouch in production ?
 
    Big Couch is not option for http group. We will rather go to Oracle.
1. **TD** Speed up transition from ASO to direct and back in times of troubles, use e.g. a file on CVMFS to change behavior of running jobs, rather then current way which only affects new tasks *Marco, Justas*

    *What's the status ?*

1. **IP** have a review and look into possible major changes *all*

    We made a plan to replace Couch with Oracle, which was accepted. Also Brian proposed a distributed ASO 
alternative which we are reviewing. Need to converge on final plan.

    A plan update emerged from the Apr 12 meeting:
1. **IP** Provisioning of new machines (DiegoC. + StefanoB. will follow-up with the HTTP group)

    In progress. David Lange is helping. Ian Bird involved. But an uphill struggle.
* **IP** Clean-up old views *DiegoC.*

    Ongoing, for May deploy. Need to cross check what needed/unused by crab server side
* **TD** Fix the update API of WMCore to delete + put instead of post *HassenR.*

    *what's the status?*
* **U** Implement a backup solution for the publication in case of couchDB failure *MarcoM.*

    *what's the status?* Is this the "move publication to schedd" thread or something else ?


