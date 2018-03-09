<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA17S03EnforceDerivedDayAssignmentsWithAllocations](AnA17S03EnforceDerivedDayAssignmentsWithAllocations "Topic revision: 5 (05 Jan 2012 - 16:47:21)") (05 Jan 2012, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?t=1520599803 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA17S03EnforceDerivedDayAssignmentsWithAllocations "Attach an image or document to this topic")  

<span id="AnA17S03EnforceDerivedDayAssignm"></span> [AnA17S03EnforceDerivedDayAssignmentsWithAllocations](AnA17S03EnforceDerivedDayAssignmentsWithAllocations)
==============================================================================================================================================================

<span id="edittable1"></span>

|                        |                                                                                                            |
|------------------------|------------------------------------------------------------------------------------------------------------|
| Story summary          | Enforce derived day assigments with non flat allocations                                                   |
| Iteration              | [AnA17MachineDerivatedAllocation](AnA17MachineDerivatedAllocation)                                         |
| FEA                    | [AnA17S03EnforceDerivedDayAssignmentsWithAllocations](AnA17S03EnforceDerivedDayAssignmentsWithAllocations) |
| Story Lead             |                                                                                                            |
| Next Story             |                                                                                                            |
| Passed acceptance test | No                                                                                                         |

### <span id="Tasks"></span> Tasks

This analysis story consists of modifying the advanced allocation methods to enforce the derived allocation model in the machines with configuration units.

When a specific allocation assigning a machine is done, derived day assignments are generated per configuration unit of the machine. Each configuration unit has a parameter called *alpha* which sets the amount of time to allocate in a derived day assignment per time allocated conventional day assignment of specific machine allocation. Let's put an example:

-   Suppose that we have a machine M with two configuration units:
    -   Configuration unit 1: alpha 0.5 -&gt; Resource John
    -   Configuration unit 2: alpha 1
-   If now the machine M is assigned in a specific allocation for 3 days with: 8h 8h 4h, the next derived day assignmnets are generated:
    -   Configuration unit 1: 4h 4h 2h (to John).
    -   Configuration unit 2: 8h 8h 4h.

<span id="TasK1"></span>

#### <span id="Modify_the_manual_allocation_to"></span><span id="Modify_the_manual_allocation_to_"></span> Modify the manual allocation to adjust the derived allocated day assignments

Now if the user modifies cells in a specific zoom level of a resource allocation of a machine M with configuration units, the derived day assignments of the configuration units of M in the dates of the period of the cells of the advanced allocation manual modification are not recalculated.

Therefore this task consist of readjusting the derived day assigmnents of the modified manual modified day assigments of the machine M.

<span id="TasK2"></span>

#### <span id="Modify_the_stretches_and_interpo"></span> Modify the stretches and interpolation advanced allocation function for specific machine allocations

As in the manual allocation the stretches and interpolation advanced allocation functions does not recalculate the derived allocations in the case of specific allocations of a machine with configuration unit. So, this task consists of doing this adjustment.

There are two moments which must be corrected:

-   On applying the stretches function from advanced allocation to a specific allocation of a machine.
-   On moving or when a task is moved with a stretches allocation function configurated to a specific machine.

<span id="TasK3"></span>

#### <span id="Modify_the_S_curve_sigmoid_alloc"></span> Modify the S-curve (sigmoid) allocation function for specific machine allocations

This task consists of modifying the S-curve to generate the derived allocations in the case of beign applied over a specific machine allocation that has been done over a machine with configuration units.

<span id="TasK4"></span>

#### <span id="Consolidation_Undo_consolidation"></span> Consolidation/Undo consolidation reallocation enforcement of derived allocations

When in a task is consolodated a progress a the day assinged are scaled in the non-consolidated period in order to try to finish the task in the same time period as was initially planned. The amount of hours finally assigned in the non-consolidated period are ***(1-progress porcentage consolidated) percentage of total amount of allocated work to the project***.

If a progress consolidation A is undone, the hours being assigned previously to the consolodation of A are flat allocated in the non-consolidated period.

Currently, however, when a consolidation/undo consolidation is done if this process affects specific machine resource allocation allocations, the derived allocations are not adjusted in the case that the machine has configuration units associated.

### <span id="User_stories"></span> User stories

-   [ItEr76S09EnforceDerivedDayAssignmentsWithAllocations](ItEr76S09EnforceDerivedDayAssignmentsWithAllocations)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                                        | [Start Date](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| Task                                                                                                                   | 20                                                                                                                   | 0                                                                                                                      | 20                                                                                                                     | Low                                                                                                                   | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                           |                                                                                                                            | [Modify the manual allocation to adjust the derived allocated day assignments](AnA17S03EnforceDerivedDayAssignmentsWithAllocations#TasK1)                         |                                                                                                                             |                                                                                                                               |                                                                                                                            |
| Task                                                                                                                   | 20                                                                                                                   | 0                                                                                                                      | 20                                                                                                                     | Low                                                                                                                   | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                           |                                                                                                                            | [Modify the stretches and interpolation advanced allocation function for specific machine allocations](AnA17S03EnforceDerivedDayAssignmentsWithAllocations#TasK2) |                                                                                                                             |                                                                                                                               |                                                                                                                            |
| Task                                                                                                                   | 20                                                                                                                   | 0                                                                                                                      | 20                                                                                                                     | Low                                                                                                                   | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                           |                                                                                                                            | [Modify the S-curve (sigmoid) allocation function for specific machine allocations](AnA17S03EnforceDerivedDayAssignmentsWithAllocations#TasK3)                    |                                                                                                                             |                                                                                                                               |                                                                                                                            |
| Task                                                                                                                   | 20                                                                                                                   | 0                                                                                                                      | 20                                                                                                                     | Low                                                                                                                   | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                           |                                                                                                                            | [Consolidation/Undo consolidation reallocation enforcement of derived allocations](AnA17S03EnforceDerivedDayAssignmentsWithAllocations#TasK4)                     |                                                                                                                             |                                                                                                                               |                                                                                                                            |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA17S03EnforceDerivedDayAssignmentsWithAllocations?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
|                                                                                                                       | 0                                                                                                                                   | 0                                                                                                                                   | ![DONE](/twiki/pub/TWiki/TWikiDocGraphics/choice-yes.gif "DONE")                                                     |
| Total                                                                                                                 | 0                                                                                                                                   | 0                                                                                                                                   | ![DONE](/twiki/pub/TWiki/TWikiDocGraphics/choice-yes.gif "DONE")                                                     |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
