<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr75S26SchedulingTests](ItEr75S26SchedulingTests "Topic revision: 4 (03 Jan 2012 - 13:16:58)") (03 Jan 2012, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](ItEr75S26SchedulingTests?t=1520599865 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr75S26SchedulingTests "Attach an image or document to this topic")  

<span id="ItEr75S26SchedulingTests"></span> [ItEr75S26SchedulingTests](ItEr75S26SchedulingTests)
================================================================================================

<span id="edittable1"></span>

|                        |                                                      |
|------------------------|------------------------------------------------------|
| Story summary          | Tests for Scheduling                                 |
| Iteration              | [ItEr75week25To52](ItEr75week25To52)                 |
| FEA                    | [ItEr75S26SchedulingTests](ItEr75S26SchedulingTests) |
| Story Lead             |                                                      |
| Next Story             |                                                      |
| Passed acceptance test | No                                                   |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Tests included about templates:

-   1 - Create a Project
-   2 - Create a Project template
-   3 - Assign the template
-   4 - Check Assigned project template
-   5 - Create a task tree
-   6 - Create a Template about the current Task tree
-   7 - Assign the template
-   8 - Check Assigned task template
-   9 - Try to delete assigned templates
-   10 - Delete all required elements

Tests included to check the correct performance of the criteria in project planning:

-   1 - Create a Criterion
-   2 - Create a Calendar
-   3 - Create a Worker
-   4 - Assign elements to a worker
    -   4.1 - Assign Criterion
    -   4.2 - Assign Calendar (Incorrect dates)
-   5 - Create a project
-   6 - Create a Task
-   7 - Try to assign the worker with the incorrect calendar
-   8 - Assign elements to a worker
    -   8.1 - Assign Criterion (Incorrect dates)
    -   8.2 - Assign Calendar
-   9 - Allocate criterion into the first task
-   10 - Check Project planning filter
-   11 - Delete all required elements

Tests included to check the correct performance of the labels in project planning:

-   1 - Create a Label
-   2 - Create a Project
-   3 - Create two tasks
-   4 - Assign the label to the first of the tasks
-   5 - Check that the label is showed when label button is pressed
-   6 - Filter the showed task by the the assigned label
-   7 - Check that just the task with the assigned label lis showed
-   8 - Delete required elements

-- [PabloFernandez](/twiki/bin/view/Main/PabloFernandez) - 13 Sep 2011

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

| [Tasks](ItEr75S26SchedulingTests?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr75S26SchedulingTests?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr75S26SchedulingTests?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr75S26SchedulingTests?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr75S26SchedulingTests?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr75S26SchedulingTests?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr75S26SchedulingTests?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr75S26SchedulingTests?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr75S26SchedulingTests?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr75S26SchedulingTests?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr75S26SchedulingTests?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Task                                                                                        | 40                                                                                        | 40                                                                                          | 0                                                                                           | Low                                                                                        |                                                                                                |                                                                                                 | Implementation                                                                                  |                                                                                                  |                                                                                                    |                                                                                                 |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr75S26SchedulingTests?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr75S26SchedulingTests?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr75S26SchedulingTests?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr75S26SchedulingTests?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
|                                                                                            | 40                                                                                                       | 0                                                                                                        | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                         |
| Total                                                                                      | 40                                                                                                       | 0                                                                                                        | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                         |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
