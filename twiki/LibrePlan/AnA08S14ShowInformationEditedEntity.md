<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA08S14ShowInformationEditedEntity](AnA08S14ShowInformationEditedEntity "Topic revision: 7 (20 Aug 2012 - 09:52:45)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](AnA08S14ShowInformationEditedEntity?t=1520599786 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA08S14ShowInformationEditedEntity "Attach an image or document to this topic")  

<span id="AnA08S14ShowInformationEditedEnt"></span> [AnA08S14ShowInformationEditedEntity](AnA08S14ShowInformationEditedEntity)
==============================================================================================================================

<span id="edittable1"></span>

|                        |                                                                            |
|------------------------|----------------------------------------------------------------------------|
| Story summary          | Show Information Edited Entity                                             |
| Iteration              | [AnA08Usability](AnA08Usability)                                           |
| FEA                    | [AnA08S14ShowInformationEditedEntity](AnA08S14ShowInformationEditedEntity) |
| Story Lead             |                                                                            |
| Next Story             |                                                                            |
| Passed acceptance test | No                                                                         |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Create_new_interface_IHumanIdent"></span> Create new interface `IHumanIdentifiable`

-   This interface will have just one method `getHumanId`. This method will be implemented in all entities that are directly manipulated in the interface to return a text identifier of the entity, this text pretends to be a human readable identifier. For example, for calendars, this method would just return the calendar name.

<!-- -->

-   We're going to show information for each entity that is edited with a common CRUD in LibrePlan. These entities are:
    -   Worker
    -   VirtualWorker
    -   Machine
    -   ExternalCompany
    -   Scenario
    -   BaseCalendar
    -   QualityForm
    -   CostCategory
    -   User
    -   Profile
    -   AdvanceType
    -   CriterionType
    -   ExceptionDayTypes
    -   LabelType
    -   UnitType
    -   TypeOfWorkHours
    -   WorkReportType

<!-- -->

-   For those classes implements interface `IHumanIdentifiable` and method `getHumanId` with following behaviour:
    -   For all entities it's going to return just the entity name.
    -   Exceptions:
        -   Worker: First name + Surname
        -   UnitType: measure

<span id="TasK2"></span>

#### <span id="Show_information_about_entity_cu"></span> Show information about entity currently being edited

-   Modify `BaseCRUDController` adding a new public final method called `updateWindowTitle`:
    -   This method will use `getEntityBeingEdited()` and call `getHumanId()` over the entity.
    -   And depending on controller `state` will update corresponding window title.

<!-- -->

-   This method will be called from `goToEditForm` for the moment.

<span id="TasK3"></span>

#### <span id="Update_information_dynamically_w"></span> Update information dynamically when user modifies entity

-   Use `ON_BLUR` event in form fields used to calculate `humanId` (usually field name) and call `updateWindowTitle` method. This will update window title while user is modifying these values.

### <span id="User_stories"></span> User stories

-   [ItEr75S14ShowInformationEditedEntity](ItEr75S14ShowInformationEditedEntity)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA08S14ShowInformationEditedEntity?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA08S14ShowInformationEditedEntity?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA08S14ShowInformationEditedEntity?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA08S14ShowInformationEditedEntity?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA08S14ShowInformationEditedEntity?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA08S14ShowInformationEditedEntity?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA08S14ShowInformationEditedEntity?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA08S14ShowInformationEditedEntity?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](AnA08S14ShowInformationEditedEntity?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA08S14ShowInformationEditedEntity?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA08S14ShowInformationEditedEntity?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| Task                                                                                                   | 20                                                                                                   | 20                                                                                                     | 0                                                                                                      | Low                                                                                                   | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                             | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | [Create new interface IHumanIdentifiable](AnA08S14ShowInformationEditedEntity#TasK1)                       |                                                                                                             |                                                                                                               |                                                                                                            |
| Task                                                                                                   | 10                                                                                                   | 10                                                                                                     | 0                                                                                                      | Low                                                                                                   | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                             | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | [Show information about entity currently being edited](AnA08S14ShowInformationEditedEntity#TasK2)          |                                                                                                             |                                                                                                               |                                                                                                            |
| Task                                                                                                   | 10                                                                                                   | 10                                                                                                     | 0                                                                                                      | Low                                                                                                   | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                             | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | [Update information dynamically when user modifies entity](AnA08S14ShowInformationEditedEntity#TasK3)      |                                                                                                             |                                                                                                               |                                                                                                            |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA08S14ShowInformationEditedEntity?sortcol=0;table=3;up=0#sorted_table "Sort by this column")      | [Spent in XpTracker](AnA08S14ShowInformationEditedEntity?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA08S14ShowInformationEditedEntity?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA08S14ShowInformationEditedEntity?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | 40                                                                                                                  | 0                                                                                                                   | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                    |
| Total                                                                                                      | 40                                                                                                                  | 0                                                                                                                   | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                    |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
