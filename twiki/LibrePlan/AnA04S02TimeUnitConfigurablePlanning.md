<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA04S02TimeUnitConfigurablePlanning](AnA04S02TimeUnitConfigurablePlanning "Topic revision: 3 (01 Dec 2010 - 16:26:38)") (01 Dec 2010, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](AnA04S02TimeUnitConfigurablePlanning?t=1520599771 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA04S02TimeUnitConfigurablePlanning "Attach an image or document to this topic")  

<span id="AnA04S02TimeUnitConfigurablePlan"></span> [AnA04S02TimeUnitConfigurablePlanning](AnA04S02TimeUnitConfigurablePlanning)
================================================================================================================================

<span id="edittable1"></span>

|                        |                                                                              |
|------------------------|------------------------------------------------------------------------------|
| Story summary          | Time unit configurable in planner                                            |
| Iteration              | [AnA04Architecture](AnA04Architecture)                                       |
| FEA                    | [AnA04S02TimeUnitConfigurablePlanning](AnA04S02TimeUnitConfigurablePlanning) |
| Story Lead             |                                                                              |
| Next Story             |                                                                              |
| Passed acceptance test | No                                                                           |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Time_unit_configurable_in_planne"></span> Time unit configurable in planner

This task consists of being able to plan with a time unit less that hours. You can plan with minutes and seconds. To accomplish this task implies to change several points:

-   Calendars and daily workable time.
-   Orders for effort estimation.
-   Scheduling algorithms to be able to allocate quantities of this new precision.

<span id="TasK2"></span>

#### <span id="Scheduling_algorithm_change_to_s"></span> Scheduling algorithm change to support dependencies and allocating in the same day.

This task is to be able to allocate in the same day two tasks with have a dependency between them.

<span id="TasK3"></span>

#### <span id="Chunk_of_time_distribution_in_la"></span> Chunk of time distribution in last day of allocation

It is needed to establish a politics related to the chunk of time to distribute among the resources satisfying a generic allocation in the last day.

<span id="TasK4"></span>

#### <span id="Replacing_use_of_getHours"></span><span id="Replacing_use_of_getHours_"></span> Replacing use of `getHours()`

In the application there are many uses of the deprecated function `getHours()` in the class `DayAssigmet`. It is necessary to replace it by the function `getDuration()`.

### <span id="Tasks_in_this_story"></span> Tasks in this story

-   [ItEr61S08TimeUnitConfigurablePlanning](ItEr61S08TimeUnitConfigurablePlanning)

<span id="edittable2"></span>

| [Tasks](AnA04S02TimeUnitConfigurablePlanning?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA04S02TimeUnitConfigurablePlanning?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA04S02TimeUnitConfigurablePlanning?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA04S02TimeUnitConfigurablePlanning?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA04S02TimeUnitConfigurablePlanning?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA04S02TimeUnitConfigurablePlanning?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA04S02TimeUnitConfigurablePlanning?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA04S02TimeUnitConfigurablePlanning?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                      | [Start Date](AnA04S02TimeUnitConfigurablePlanning?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA04S02TimeUnitConfigurablePlanning?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA04S02TimeUnitConfigurablePlanning?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Task                                                                                                    | 10                                                                                                    | 10                                                                                                      | 0                                                                                                       | Low                                                                                                    | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                            | [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez)                                                         | [Time unit configurable in planner](AnA04S02TimeUnitConfigurablePlanning#TasK1)                                                  |                                                                                                              |                                                                                                                |                                                                                                             |
| Task                                                                                                    | 10                                                                                                    | 10                                                                                                      | 0                                                                                                       | Low                                                                                                    | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                            | [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez)                                                         | [Scheduling algorithm change to support dependencies and allocating in the same day](AnA04S02TimeUnitConfigurablePlanning#TasK2) |                                                                                                              |                                                                                                                |                                                                                                             |
| Task                                                                                                    | 10                                                                                                    | 10                                                                                                      | 0                                                                                                       | Low                                                                                                    | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                            | [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez)                                                         | [Chunk of time distribution in last day of allocation](AnA04S02TimeUnitConfigurablePlanning#TasK3)                               |                                                                                                              |                                                                                                                |                                                                                                             |
| Task                                                                                                    | 2                                                                                                     | 2                                                                                                       | 0                                                                                                       | Low                                                                                                    | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                            | [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde)                                                       | [Replacing use of =getHours()=](AnA04S02TimeUnitConfigurablePlanning#TasK4)                                                      |                                                                                                              |                                                                                                                |                                                                                                             |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
