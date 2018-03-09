<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr75S05CalendarAdminInterfaceItEr74S06](ItEr75S05CalendarAdminInterfaceItEr74S06 "Topic revision: 7 (03 Jan 2012 - 13:16:56)") (03 Jan 2012, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](ItEr75S05CalendarAdminInterfaceItEr74S06?t=1520599857 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr75S05CalendarAdminInterfaceItEr74S06 "Attach an image or document to this topic")  

<span id="ItEr75S05CalendarAdminInterfaceI"></span> [ItEr75S05CalendarAdminInterfaceItEr74S06](ItEr75S05CalendarAdminInterfaceItEr74S06)
========================================================================================================================================

<span id="edittable1"></span>

|                        |                                                                                      |
|------------------------|--------------------------------------------------------------------------------------|
| Story summary          | Calendar administration interface refactoring                                        |
| Iteration              | [ItEr75week25To52](ItEr75week25To52)                                                 |
| FEA                    | [ItEr75S05CalendarAdminInterfaceItEr74S06](ItEr75S05CalendarAdminInterfaceItEr74S06) |
| Story Lead             |                                                                                      |
| Next Story             |                                                                                      |
| Passed acceptance test | No                                                                                   |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

A new constraint when adding a work week which it was not specified in the previous specification. If the new work week includes whole another week, causing that this one is overwritten:

use case: DA \[ - \] \[ 10 \] DB \[ 11 \] \[ 20 \] DC \[ 21 \] \[ 30 \]

and adding \[ 11 \] \[ 26 \]

DA \[ - \] \[ 10 \] DB --&gt; is removed DN \[11\]\[26\] DC \[27\]\[30\]

the system does not must permit this operation and let the user remove or update handy the work week in the work weeks list.

-- [SusanaMontes](/twiki/bin/view/Main/SusanaMontes) - 20 Jun 2011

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

| [Tasks](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Task                                                                                                        | 3                                                                                                         | 12                                                                                                          | 0                                                                                                           | Low                                                                                                        | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                               | [Corrections in calendars listing](AnA08S09CalendarAdminInterface#TasK4)                                        |                                                                                                                  |                                                                                                                    |                                                                                                                 |
| Task                                                                                                        | 2                                                                                                         | 8                                                                                                           | 0                                                                                                           | Low                                                                                                        | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                               | [Change the format of the summary work week line in work weeks table](AnA08S09CalendarAdminInterface#TasK5)     |                                                                                                                  |                                                                                                                    |                                                                                                                 |
| Task                                                                                                        | 2                                                                                                         | 10                                                                                                          | 0                                                                                                           | Low                                                                                                        | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                               | [Change layout in calendars](AnA08S09CalendarAdminInterface#TasK6)                                              |                                                                                                                  |                                                                                                                    |                                                                                                                 |
| Task                                                                                                        | 2                                                                                                         | 4                                                                                                           | 0                                                                                                           | Low                                                                                                        | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                               | [Create default work week of non-derived calendar](AnA08S09CalendarAdminInterface#TasK7)                        |                                                                                                                  |                                                                                                                    |                                                                                                                 |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr75S05CalendarAdminInterfaceItEr74S06?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                          | 34                                                                                                                       | 0                                                                                                                        | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                         |
| Total                                                                                                      | 34                                                                                                                       | 0                                                                                                                        | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                         |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
