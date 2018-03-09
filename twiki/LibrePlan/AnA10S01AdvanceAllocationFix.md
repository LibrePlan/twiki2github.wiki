<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA10S01AdvanceAllocationFix](AnA10S01AdvanceAllocationFix "Topic revision: 2 (07 Feb 2011 - 11:24:39)") (07 Feb 2011, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](AnA10S01AdvanceAllocationFix?t=1520599790 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA10S01AdvanceAllocationFix "Attach an image or document to this topic")  

<span id="AnA10S01AdvanceAllocationFix"></span> [AnA10S01AdvanceAllocationFix](AnA10S01AdvanceAllocationFix)
============================================================================================================

<span id="edittable1"></span>

|                        |                                                              |
|------------------------|--------------------------------------------------------------|
| Story summary          | Advance allocation fix                                       |
| Iteration              | [AnA10AdvanceAllocationWindow](AnA10AdvanceAllocationWindow) |
| FEA                    | [AnA10S01AdvanceAllocationFix](AnA10S01AdvanceAllocationFix) |
| Story Lead             |                                                              |
| Next Story             |                                                              |
| Passed acceptance test | No                                                           |

### <span id="Tasks"></span> Tasks

#### <span id="Disable_start_end_dates_changes"></span><span id="Disable_start_end_dates_changes_"></span> Disable start/end dates changes in advance allocation to tasks

This task it to prevent dependency updates problems in advance allocation window on saving as a temporary solution before including in this window the dependency travel subsystem.

The steps to correct this are:

-   Forbide to add new cells in front of the start date and after the end date of a task.
-   Forbide to put to zero cells in a resource allocation if that change causes the start or end date of the task to change. Important to design how to implement this. Possible solutions:
    -   Not changing the start/end date if we put zeros after the start date or before the end date.
    -   Detecting when an edition causes the start/end date to be updated.

From the interface point of view the cells outside the interval of a task must be marked disabled and, inside a task, they must be edited but we have to control how to avoid the changes in the start date and end date (both for specific resource allocation / general resource allocation).

![warning](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif) It is needed to take into account too the consolidated hours of a task. They are not changeable. ![warning](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif) Now there are several things strange with the cell style: days before start day are not updatable however the days after the end are updatable, there is one day before the start day which is updatable. Fix these things properly.

### <span id="User_stories"></span> User stories

-   [ItEr69S08AdvanceAllocationFix](ItEr69S08AdvanceAllocationFix)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA10S01AdvanceAllocationFix?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA10S01AdvanceAllocationFix?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA10S01AdvanceAllocationFix?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA10S01AdvanceAllocationFix?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA10S01AdvanceAllocationFix?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA10S01AdvanceAllocationFix?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA10S01AdvanceAllocationFix?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA10S01AdvanceAllocationFix?sortcol=7;table=2;up=0#sorted_table "Sort by this column")  | [Start Date](AnA10S01AdvanceAllocationFix?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA10S01AdvanceAllocationFix?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA10S01AdvanceAllocationFix?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Task                                                                                            | 7                                                                                             | 7                                                                                               | 0                                                                                               | Low                                                                                            | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                    | [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez)                                                 | [Disable start/end dates changes in advance allocation to tasks](AnA10S01AdvanceAllocationFix#TasK1) |                                                                                                      |                                                                                                        |                                                                                                     |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA10S01AdvanceAllocationFix?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](AnA10S01AdvanceAllocationFix?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA10S01AdvanceAllocationFix?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA10S01AdvanceAllocationFix?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez)                                            | 7                                                                                                            | 0                                                                                                            | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                             |
| Total                                                                                          | 7                                                                                                            | 0                                                                                                            | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                             |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
