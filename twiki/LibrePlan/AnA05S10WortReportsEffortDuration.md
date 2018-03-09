<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA05S10WortReportsEffortDuration](AnA05S10WortReportsEffortDuration "Topic revision: 4 (03 Jan 2012 - 15:18:21)") (03 Jan 2012, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](AnA05S10WortReportsEffortDuration?t=1520599775 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA05S10WortReportsEffortDuration "Attach an image or document to this topic")  

<span id="AnA05S10WortReportsEffortDuratio"></span> [AnA05S10WortReportsEffortDuration](AnA05S10WortReportsEffortDuration)
==========================================================================================================================

<span id="edittable1"></span>

|                        |                                                                        |
|------------------------|------------------------------------------------------------------------|
| Story summary          | Introduce Effort Duration in Work Reports                              |
| Iteration              | [AnA04Architecture](AnA04Architecture)                                 |
| FEA                    | [AnA05S10WortReportsEffortDuration](AnA05S10WortReportsEffortDuration) |
| Story Lead             |                                                                        |
| Next Story             |                                                                        |
| Passed acceptance test | No                                                                     |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Modify_the_field_numHours_in_Wor"></span> Modify the field numHours in WorkReportLine to be EffortDuration

Currently the field `numHours` in `WorkReportLine` is of type **Integer**. Because of that at present it is not possible to track time which is not a multiple of an hour.

In order to overcome this, this task consists of using the type `EffortDuration` to save the amount of work done in a `WorkReportLine`. There is an Hibernate type for this `org.navalplanner.business.workingday.hibernate.EffortDurationType`.

Besides changing the above in the database, it is needed to do the following things:

-   At interface level use the component to introduce hours and minutes sepatared by colon (:). It is used in the resource allocation and in advanced allocation windows.
-   Examine the places where this field is used for calculation and change then accordinly. For instance, it is needed to change:
    -   Some reports
    -   The tab in the WBS where the addittion of worked hours is displayed.
    -   The earned value management.

<span id="TasK2"></span>

#### <span id="Create_Liquibase_configuration_t"></span> Create Liquibase configuration to migrate data

We are changing the type of a column from `Integer` to `EffortDuration`. Because of this, in order to avoid data loss we should elaborate a proper Liquibase configuration to conver integer values to `EfforDuration` types.

### <span id="User_stories"></span> User stories

-   [ItEr75S22WortReportsEffortDuration](ItEr75S22WortReportsEffortDuration)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA05S10WortReportsEffortDuration?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA05S10WortReportsEffortDuration?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA05S10WortReportsEffortDuration?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA05S10WortReportsEffortDuration?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA05S10WortReportsEffortDuration?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA05S10WortReportsEffortDuration?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA05S10WortReportsEffortDuration?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA05S10WortReportsEffortDuration?sortcol=7;table=2;up=0#sorted_table "Sort by this column")    | [Start Date](AnA05S10WortReportsEffortDuration?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA05S10WortReportsEffortDuration?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA05S10WortReportsEffortDuration?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Task                                                                                                 | 20                                                                                                 | 36                                                                                                   | 0                                                                                                    | Low                                                                                                 | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                         | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                                          | [Modify the field numHours in WorkReportLine to be EffortDuration](AnA05S10WortReportsEffortDuration#TasK1) |                                                                                                           |                                                                                                             |                                                                                                          |
| Task                                                                                                 | 20                                                                                                 | 0.5                                                                                                  | 0                                                                                                    | Low                                                                                                 | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                         | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                                          | [Create Liquibase configuration to migrate data](AnA05S10WortReportsEffortDuration#TasK2)                   |                                                                                                           |                                                                                                             |                                                                                                          |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA05S10WortReportsEffortDuration?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](AnA05S10WortReportsEffortDuration?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA05S10WortReportsEffortDuration?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA05S10WortReportsEffortDuration?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                                     | 36.5                                                                                                              | 0                                                                                                                 | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                  |
| Total                                                                                               | 36.5                                                                                                              | 0                                                                                                                 | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                  |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
