<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr77S17AutomaticBudgeting](ItEr77S17AutomaticBudgeting "Topic revision: 4 (07 Jun 2013 - 11:11:49)") (07 Jun 2013, [LorenzoTilve](/twiki/bin/view/Main/LorenzoTilve))[Edit](ItEr77S17AutomaticBudgeting?t=1520599885 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr77S17AutomaticBudgeting "Attach an image or document to this topic")  

<span id="ItEr77S17AutomaticBudgeting"></span> [ItEr77S17AutomaticBudgeting](ItEr77S17AutomaticBudgeting)
=========================================================================================================

<span id="edittable1"></span>

|                        |                                                                             |
|------------------------|-----------------------------------------------------------------------------|
| Story summary          | Automatic budgeting based on task criteria requirement and hour estimations |
| Iteration              | [ItEr77Week34To44](ItEr77Week34To44)                                        |
| FEA                    | [ItEr77S17AutomaticBudgeting](ItEr77S17AutomaticBudgeting)                  |
| Story Lead             |                                                                             |
| Next Story             |                                                                             |
| Passed acceptance test | No                                                                          |

**Acceptance Criteria**

-   [AnA22S01AutomaticBudgeting](AnA22S01AutomaticBudgeting)
    -   Implementation a link between criteria and cost categories.
    -   Configuration of the standard type of hours for the budget calculation.
    -   Creation of a new column of calculated budget per task on the WBS
    -   Inclusion of the project status of this new column

**Additional Specification Comments**

**Implementation Notes**

On top of the previously identified tasks, it's necessary to modify the gantt view in order that the methods that use the bueget now use the new calculated method, instead of the manual one. The same thing for the project details general data perspective, and the cost tab on the orderElement popup.

-- [LorenzoTilve](/twiki/bin/view/Main/LorenzoTilve) - 07 Jun 2013

|     |     |
|-----|-----|
|     |     |

**Delay Causes**

**Final or Pending Considerations**

|     |     |
|-----|-----|
|     |     |

### <span id="Commits"></span> Commits

%RPSHOWGITCOMMITS%

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](ItEr77S17AutomaticBudgeting?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr77S17AutomaticBudgeting?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr77S17AutomaticBudgeting?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr77S17AutomaticBudgeting?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr77S17AutomaticBudgeting?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr77S17AutomaticBudgeting?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr77S17AutomaticBudgeting?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr77S17AutomaticBudgeting?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr77S17AutomaticBudgeting?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr77S17AutomaticBudgeting?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr77S17AutomaticBudgeting?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Task                                                                                           | 0                                                                                            | 0                                                                                              | 0                                                                                              | Low                                                                                           | [LorenzoTilve](/twiki/bin/view/Main/LorenzoTilve)                                                 | [LorenzoTilve](/twiki/bin/view/Main/LorenzoTilve)                                                  | Implementation                                                                                     |                                                                                                     |                                                                                                       |                                                                                                    |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
