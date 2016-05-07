######RATIONALE

Because JavaScript is single-threaded and works on a loop-stack, you can be assured that if you have control, then control is not relinquished until you have ended your stream of commands.  

The problem with async functionality is that you can not predict when all of the competing requests will be served. While it is attractive to do this entire process synchronously, this would impede the efficiency of the process because  
* async downloads can occur in the background simultaneously, hence more efficiently; and  
* while the fetching is completing, off-process events can be completed (like page layouts).  

The problem then becomes ensuring that control is handed over to a process only when it has all of its requirements prefetched. This gives the impression that the code is requiring modules synchronously, but in reality some or all of a module's requirements will have been simply downloaded already and registered to be reused and others downloaded just prior to the code being executed.

**An important corollary of this rationale is that your code may have small delays while new requirements are prefetched and that you should structure your process control with hand-overs between modules rather than just loading modules haphazardly.**  