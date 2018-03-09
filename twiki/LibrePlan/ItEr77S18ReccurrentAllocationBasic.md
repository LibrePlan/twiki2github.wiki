<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr77S18ReccurrentAllocationBasic](ItEr77S18ReccurrentAllocationBasic "Topic revision: 4 (12 Jul 2013 - 17:04:08)") (12 Jul 2013, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](ItEr77S18ReccurrentAllocationBasic?t=1520599885 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr77S18ReccurrentAllocationBasic "Attach an image or document to this topic")  

<span id="ItEr77S18ReccurrentAllocationBas"></span> [ItEr77S18ReccurrentAllocationBasic](ItEr77S18ReccurrentAllocationBasic)
============================================================================================================================

<span id="edittable1"></span>

|                        |                                                                          |
|------------------------|--------------------------------------------------------------------------|
| Story summary          | Recurrent Allocation Basic                                               |
| Iteration              | [ItEr77Week34To44](ItEr77Week34To44)                                     |
| FEA                    | [ItEr77S18ReccurrentAllocationBasic](ItEr77S18ReccurrentAllocationBasic) |
| Story Lead             |                                                                          |
| Next Story             |                                                                          |
| Passed acceptance test | No                                                                       |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

#### <span id="Data_model_to_store_the_recurren"></span> Data model to store the recurrent information

-- [JavierMoran](/twiki/bin/view/Main/JavierMoran) - 28 Jun 2013

I start by saving the peridiocity. I use an enum type in Hibernate and will be incorporated in the class `Task` in the existent component called `recurrenceInformation`.

It was tried to create an internal class enum but the Hibernate framework was not able to locate it. Therefore, it was refactorized to an external class `org.libreplan.business.recurring.RecurrencePeriodicity`.

It was also added the Liquibase information to create the new database column. ![warning](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif) It was added a default value of 0 that has to validated as correct as default value for the `recurrencePeriodicity` column.

Next thing to start is to visualize and save the recurring information.

#### <span id="Save_basic_data_for_recurrent_al"></span> Save basic data for recurrent allocation

-- [JavierMoran](/twiki/bin/view/Main/JavierMoran) - 12 Jul 2013

I browsed through the code to know where the introduction of the new behavior can be inserted. Notes of the code browsing:

-   `ResultAllocationModel`.
    -   It is invoked `accept()` to apply the resource allocations over the PlanningState
    -   It uses the class `AllocationRowsHandler` to do the allocations and it returns a `AllocationResult`.
    -   The `AllocationResult` is applied to the `PlanningState` and to the task of the `ResourceAllocationModel`

**Delay Causes**

**Final or Pending Considerations**

### <span id="Commits"></span> Commits

%RPSHOWGITCOMMITS%

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](ItEr77S18ReccurrentAllocationBasic?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr77S18ReccurrentAllocationBasic?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr77S18ReccurrentAllocationBasic?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr77S18ReccurrentAllocationBasic?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr77S18ReccurrentAllocationBasic?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr77S18ReccurrentAllocationBasic?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr77S18ReccurrentAllocationBasic?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr77S18ReccurrentAllocationBasic?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr77S18ReccurrentAllocationBasic?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr77S18ReccurrentAllocationBasic?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr77S18ReccurrentAllocationBasic?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Task                                                                                                  | 100                                                                                                 | 0                                                                                                     | 100                                                                                                   | Low                                                                                                  |                                                                                                          | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                           | [Data model to store the recurrent information](AnA09S12ReccurrentAllocationBasic#TasK1)                  |                                                                                                            |                                                                                                              |                                                                                                           |
| Task                                                                                                  | 100                                                                                                 | 0                                                                                                     | 100                                                                                                   | Low                                                                                                  |                                                                                                          | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                           | [Save basic data for recurrent allocation](AnA09S12ReccurrentAllocationBasic#TasK2)                       |                                                                                                            |                                                                                                              |                                                                                                           |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
