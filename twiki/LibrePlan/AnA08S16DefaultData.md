<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA08S16DefaultData](AnA08S16DefaultData "Topic revision: 6 (03 Jan 2012 - 16:39:13)") (03 Jan 2012, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](AnA08S16DefaultData?t=1520599787 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA08S16DefaultData "Attach an image or document to this topic")  

<span id="AnA08S16DefaultData"></span> [AnA08S16DefaultData](AnA08S16DefaultData)
=================================================================================

<span id="edittable1"></span>

|                        |                                            |
|------------------------|--------------------------------------------|
| Story summary          | Create default data                        |
| Iteration              | [AnA08Usability](AnA08Usability)           |
| FEA                    | [AnA08S16DefaultData](AnA08S16DefaultData) |
| Story Lead             |                                            |
| Next Story             |                                            |
| Passed acceptance test | No                                         |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Create_default_data_in_entities"></span> Create default data in entities

This task is to improve current default data to insert more suitable values. These default data are inserted by `Bootstrappers` on application launching. If they find empty the entity they are initialization in the database they insert the default data.

The new default data will be the following:

***Criteria***

-   Location
    -   Africa
    -   America
    -   Asia
    -   Australia
    -   Europe

<!-- -->

-   Category
    -   Manager
    -   Senior worker
    -   Junior worker

<!-- -->

-   Skill

***Labels***

-   Priority
    -   High urgency
    -   Medium urgency
    -   Low urgency

***Hours Type***

-   Default
    -   30
-   Overtime
    -   50

***Work report model***

-   Name: Default
-   Resource: Line
-   Task: Line
-   Date: Line

***Exception types***

-   Resource Holiday
    -   Yellow
    -   Standard Effort: 0h
    -   Extra Effort: 0h

<!-- -->

-   Bank holiday
    -   Red
    -   Standard Effort: 0h
    -   Extra Effort: 0h

<!-- -->

-   Half-day holiday
    -   Orange
    -   Standard Effort: 4h
    -   Extra Effrot: 0h

<!-- -->

-   Leave
    -   Magenta
    -   Standard Effort: 0h
    -   Extra Effort: 0h

<!-- -->

-   Strike
    -   Purple
    -   Standard Effort: 0h
    -   Extra Effort: 0h

<span id="TasK2"></span>

#### <span id="Insert_empty_conditions_to_inser"></span> Insert empty conditions to insert default data

Now there is a problem. If a user does not like the default data and remove then, on stopping the application and starting it again the default data will be inserted again.

This provokes that people cannot erase never default data.

Therefore, the solution is to insert in each bootstrapper a condition to insert the default data just if the the entity it is reponsible for has not any value in the database.

### <span id="User_stoties"></span> User stoties

-   [ItEr75S29DefaultData](ItEr75S29DefaultData)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA08S16DefaultData?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA08S16DefaultData?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA08S16DefaultData?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA08S16DefaultData?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA08S16DefaultData?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA08S16DefaultData?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA08S16DefaultData?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA08S16DefaultData?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](AnA08S16DefaultData?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA08S16DefaultData?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA08S16DefaultData?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Task                                                                                   | 4                                                                                    | 4                                                                                      | 0                                                                                      | Low                                                                                   | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                           | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                            | [Create default data in entities](AnA08S16DefaultData#TasK1)                               |                                                                                             |                                                                                               |                                                                                            |
| Task                                                                                   | 4                                                                                    | 4                                                                                      | 0                                                                                      | Low                                                                                   | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                           | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                            | [Insert empty conditions to insert default data](AnA08S16DefaultData#TasK2)                |                                                                                             |                                                                                               |                                                                                            |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA08S16DefaultData?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](AnA08S16DefaultData?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA08S16DefaultData?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA08S16DefaultData?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                       | 8                                                                                                   | 0                                                                                                   | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                    |
| Total                                                                                 | 8                                                                                                   | 0                                                                                                   | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                    |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
