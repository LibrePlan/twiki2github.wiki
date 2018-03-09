<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr75S14ShowInformationEditedEntity](ItEr75S14ShowInformationEditedEntity "Topic revision: 9 (03 Jan 2012 - 13:16:57)") (03 Jan 2012, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](ItEr75S14ShowInformationEditedEntity?t=1520599860 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr75S14ShowInformationEditedEntity "Attach an image or document to this topic")  

<span id="ItEr75S14ShowInformationEditedEn"></span> [ItEr75S14ShowInformationEditedEntity](ItEr75S14ShowInformationEditedEntity)
================================================================================================================================

<span id="edittable1"></span>

|                        |                                                                              |
|------------------------|------------------------------------------------------------------------------|
| Story summary          | Show Information Edited Entity                                               |
| Iteration              | [ItEr75week25To52](ItEr75week25To52)                                         |
| FEA                    | [ItEr75S14ShowInformationEditedEntity](ItEr75S14ShowInformationEditedEntity) |
| Story Lead             |                                                                              |
| Next Story             |                                                                              |
| Passed acceptance test | No                                                                           |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Created `IHumanIdentifiable` and implemented expected behaviour for `LabelType` entity.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 06 Jul 2011

Implemented behaviour for exception days and machines too.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 07 Jul 2011

The folowing entities are implemented: Machine, ExternalCompany, Scenario, QualityForm, CostCategory, User, Profile, AdvanceType, ExceptionDayTypes, LabelType, UnitType, TypeOfWorkHours

Pending: WorkReportType

BaseCalendar[?](BaseCalendar?topicparent=LibrePlan.ItEr75S14ShowInformationEditedEntity "Create this topic") and CriterionType[?](CriterionType?topicparent=LibrePlan.ItEr75S14ShowInformationEditedEntity "Create this topic") entities can't be implemented

Worker and VirtualWorker[?](VirtualWorker?topicparent=LibrePlan.ItEr75S14ShowInformationEditedEntity "Create this topic") entities can't be implemented too.

-- [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) - 20 Jul 2011

Worker and VirtualWorker are not going to extend `BaseCRUDController` because of they share the same controller. A specific implementation has been done in order to show information about the worker (or virtual worker) being edited.

For BaseCalendar a specific implementation was done too (the controller is reused in worker edition).

Now we have just 2 entities pending to show information: WorkReportType (this will be adapted to `BaseCRUDController`) and CriterionType

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 20 Jul 2011

Finally both WorkReportType and CriterionType were adapted too `BaseCRUDController`.

This task is completed now.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 21 Jul 2011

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

| [Tasks](ItEr75S14ShowInformationEditedEntity?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr75S14ShowInformationEditedEntity?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr75S14ShowInformationEditedEntity?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr75S14ShowInformationEditedEntity?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr75S14ShowInformationEditedEntity?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr75S14ShowInformationEditedEntity?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr75S14ShowInformationEditedEntity?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr75S14ShowInformationEditedEntity?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr75S14ShowInformationEditedEntity?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr75S14ShowInformationEditedEntity?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr75S14ShowInformationEditedEntity?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Task                                                                                                    | 0.5                                                                                                   | 3                                                                                                       | 0                                                                                                       | Low                                                                                                    | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                               | [Create new interface IHumanIdentifiable](AnA08S14ShowInformationEditedEntity#TasK1)                        |                                                                                                              |                                                                                                                |                                                                                                             |
| Task                                                                                                    | 20                                                                                                    | 20                                                                                                      | 0                                                                                                       | Low                                                                                                    | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)  | [Create new interface IHumanIdentifiable](AnA08S14ShowInformationEditedEntity#TasK1)                        |                                                                                                              |                                                                                                                |                                                                                                             |
| Task                                                                                                    | 0.5                                                                                                   | 4.25                                                                                                    | 0                                                                                                       | Low                                                                                                    | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                               | [Show information about entity currently being edited](AnA08S14ShowInformationEditedEntity#TasK2)           |                                                                                                              |                                                                                                                |                                                                                                             |
| Task                                                                                                    | 10                                                                                                    | 10                                                                                                      | 0                                                                                                       | Low                                                                                                    | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)  | [Show information about entity currently being edited](AnA08S14ShowInformationEditedEntity#TasK2)           |                                                                                                              |                                                                                                                |                                                                                                             |
| Task                                                                                                    | 1                                                                                                     | 2                                                                                                       | 0                                                                                                       | Low                                                                                                    | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                               | [Update information dynamically when user modifies entity](AnA08S14ShowInformationEditedEntity#TasK3)       |                                                                                                              |                                                                                                                |                                                                                                             |
| Task                                                                                                    | 10                                                                                                    | 10                                                                                                      | 0                                                                                                       | Low                                                                                                    | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)  | [Update information dynamically when user modifies entity](AnA08S14ShowInformationEditedEntity#TasK3)       |                                                                                                              |                                                                                                                |                                                                                                             |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr75S14ShowInformationEditedEntity?sortcol=0;table=3;up=0#sorted_table "Sort by this column")     | [Spent in XpTracker](ItEr75S14ShowInformationEditedEntity?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr75S14ShowInformationEditedEntity?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr75S14ShowInformationEditedEntity?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | 9.25                                                                                                                 | 0                                                                                                                    | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                     |
| [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | 40                                                                                                                   | 0                                                                                                                    | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                     |
| Total                                                                                                      | 49.25                                                                                                                | 0                                                                                                                    | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                     |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
