<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA19S01MoneyCostMonitoringSystem](AnA19S01MoneyCostMonitoringSystem "Topic revision: 2 (14 Mar 2012 - 16:07:29)") (14 Mar 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](AnA19S01MoneyCostMonitoringSystem?t=1520599804 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA19S01MoneyCostMonitoringSystem "Attach an image or document to this topic")  

<span id="AnA19S01MoneyCostMonitoringSyste"></span> [AnA19S01MoneyCostMonitoringSystem](AnA19S01MoneyCostMonitoringSystem)
==========================================================================================================================

<span id="edittable1"></span>

|                        |                                                                        |
|------------------------|------------------------------------------------------------------------|
| Story summary          | Money Based Cost Monitoring System                                     |
| Iteration              | [AnA19CostModule](AnA19CostModule)                                     |
| FEA                    | [AnA19S01MoneyCostMonitoringSystem](AnA19S01MoneyCostMonitoringSystem) |
| Story Lead             |                                                                        |
| Next Story             |                                                                        |
| Passed acceptance test | No                                                                     |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Incorporate_a_field_in_the_task"></span><span id="Incorporate_a_field_in_the_task_"></span> Incorporate a field in the task to store the budget to represent the amount of money that the task is expected to cost

The Project Details perspective and, inside it, the WBS tab. In the WBS tab a column called Budget will be added.

This new column will have the the following features:

-   By default it will have a value of 0.
-   It will be editable in the leaf tasks.
-   In the containers will be read-only and the value that it will show will be the addition of all the the Budget column of its descendants.

<span id="TasK2"></span>

#### <span id="Graphic_representation"></span> Graphic representation

The graphic representation of this money based method to monitor the cost will be following:

-   It will be included a second cost bar on top of the task. It will called it Money Cost Bar.
-   It will be possible to enable/disable the Money Cost Bar, its display, with a button in the toolbar similar to the ones for turning on/off the progress display, the cost display.
-   There will be the possibility to see at the same time the Money Cost Bar and the Hours Cost Bar.

The representation of the Money Cost Bar will consist of next points:

-   **Money Cost Bar for tasks**  
    It will consist of:
    -   The length that represents the Budget configured in the WBS, will be the duration of the task.
    -   The Money Cost Bar will have a duration for a task equal to: `(Amount_Money_Spent/Budget)*Task_Length`

<!-- -->

-   **Money Cost Bar for the containers**  
    It will consist of:
    -   The Budget of the container is the sum of the budget of all the tasks and containers being inside.
    -   The length that represents the 100% of the budget of the container is the length of the container.
    -   The Money Cost Bar will have a duration for a container equal to: `(Amount_Money_Spent_By_All_Container_Descendants/Sum_Budget_All_Container_Descendants)*Container_Length`

`Amount_Money_Spent` will be calculated according to the following formula:

    Sum of all the hours devoted to a task multiplied by the cost of each hour according to these parameters (type of hour, cost category of the resource, date of the work report)

### <span id="User_stories"></span> User stories

-   [ItEr76S17MoneyCostMonitoringSystem](ItEr76S17MoneyCostMonitoringSystem)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA19S01MoneyCostMonitoringSystem?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA19S01MoneyCostMonitoringSystem?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA19S01MoneyCostMonitoringSystem?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA19S01MoneyCostMonitoringSystem?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA19S01MoneyCostMonitoringSystem?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA19S01MoneyCostMonitoringSystem?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA19S01MoneyCostMonitoringSystem?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA19S01MoneyCostMonitoringSystem?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                                                          | [Start Date](AnA19S01MoneyCostMonitoringSystem?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA19S01MoneyCostMonitoringSystem?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA19S01MoneyCostMonitoringSystem?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Task                                                                                                 | 5                                                                                                  | 5                                                                                                    | 0                                                                                                    | Low                                                                                                 | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                         | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                            | [Incorporate a field in the task to store the budget to represent the amount of money that the task is expected to cost](AnA19S01MoneyCostMonitoringSystem#TasK1) |                                                                                                           |                                                                                                             |                                                                                                          |
| Task                                                                                                 | 16                                                                                                 | 16                                                                                                   | 0                                                                                                    | Low                                                                                                 | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                         | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                            | [Graphic representation](AnA19S01MoneyCostMonitoringSystem#TasK2)                                                                                                 |                                                                                                           |                                                                                                             |                                                                                                          |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
