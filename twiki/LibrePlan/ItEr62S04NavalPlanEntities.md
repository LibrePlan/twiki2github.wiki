<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr62S04NavalPlanEntities](ItEr62S04NavalPlanEntities "Topic revision: 7 (20 Aug 2012 - 09:52:48)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr62S04NavalPlanEntities?t=1520599817 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr62S04NavalPlanEntities "Attach an image or document to this topic")  

<span id="ItEr62S04NavalPlanEntities"></span> [ItEr62S04NavalPlanEntities](ItEr62S04NavalPlanEntities)
======================================================================================================

<span id="edittable1"></span>

|                        |                                                          |
|------------------------|----------------------------------------------------------|
| Story summary          | Code generation for LibrePlan entities                   |
| Iteration              | [ItEr62week41To43](ItEr62week41To43)                     |
| FEA                    | [ItEr62S04NavalPlanEntities](ItEr62S04NavalPlanEntities) |
| Story Lead             |                                                          |
| Next Story             |                                                          |
| Passed acceptance test | No                                                       |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

### <span id="It_was_performed_the_followings"></span><span id="It_was_performed_the_followings_"></span> It was performed the followings tasks:

It was added the default separator to generate the code sequences of the child entities.

It was added a new functionality to EntitySequenceDAO to skip repeated code sequences.If code sequence is added by importation services , this functionality lets skip repeated codes and update the last value of the entity code sequence.

It was added the Spanish and Galician translations for the labels on the configuration interface.

It was replaced the generated code by the code sequence for each of the following entities.

-   Type of work hours.
-   Material category.
-   Base calendars.
-   Work Report and its work report lines.
-   Resource calendars.
-   Calendar Exception
-   Calendar Data
-   Calendar Availability.

It was changed the configuration interface. It was deleted the border of each grid of the sequences code. It was added a ToolTipText on the code sequence row.This message informing that it can not be modified if the code sequence is being used. Also it was added a message informing on deleting sequences. If the sequence is the last one then it is shown a message informing that it can not be deleted because at least one sequence is necessary

It was added the IntegrationEntityModel to auto-generated code management.This class generalizes the methods for managing the auto-generated codes and so reuse them on each model.

Replacing the generated code by the code sequence for each of the following entities .

-   WorkReportType
-   Material
-   HoursGroup
-   CalendarExceptionType
-   CostCategory
-   HourCost

The code of the following entities always is generated:

-   ResourcesCostCategoryAssignment
-   CriterionSatisfaction
-   ResourceCalendar

Changing the service of the resources to check if the resource calendar, the criterion satisfactions or the assignment of resource cost category have not code, so this one is generated. Including of the Spanish and Galician translations for the labels on the modified models and the controllers . It has not deleted the method generateCode of the IntegrationEntity class.

-- [SusanaMontes](/twiki/bin/view/Main/SusanaMontes) - 20 Oct 2010

|     |     |
|-----|-----|
|     |     |

**Delay Causes**

**Final or Pending Considerations**

It should be adding the Work report type service.

-- [SusanaMontes](/twiki/bin/view/Main/SusanaMontes) - 28 Oct 2010

It should be reload the configuration before saving , because it can throw a version error.

-- [SusanaMontes](/twiki/bin/view/Main/SusanaMontes) - 28 Oct 2010

|     |     |
|-----|-----|
|     |     |

### <span id="Entregables_de_c_digo"></span> Entregables de código

%RPSHOWGITCOMMITS%

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](ItEr62S04NavalPlanEntities?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr62S04NavalPlanEntities?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr62S04NavalPlanEntities?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr62S04NavalPlanEntities?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr62S04NavalPlanEntities?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr62S04NavalPlanEntities?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr62S04NavalPlanEntities?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr62S04NavalPlanEntities?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr62S04NavalPlanEntities?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr62S04NavalPlanEntities?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr62S04NavalPlanEntities?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Task                                                                                          | 10                                                                                          | 48                                                                                            | 0                                                                                             | Low                                                                                          | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                  | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                 | [LibrePlan configuration for generated entity codes](AnA04S01NavalPlanEntities#TasK1)             |                                                                                                    |                                                                                                      |                                                                                                   |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr62S04NavalPlanEntities?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr62S04NavalPlanEntities?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr62S04NavalPlanEntities?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr62S04NavalPlanEntities?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                            | 48                                                                                                         | 0                                                                                                          | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                           |
| Total                                                                                        | 48                                                                                                         | 0                                                                                                          | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                           |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
