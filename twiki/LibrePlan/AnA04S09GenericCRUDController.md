<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA04S09GenericCRUDController](AnA04S09GenericCRUDController "Topic revision: 3 (07 Jul 2011 - 16:33:53)") (07 Jul 2011, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](AnA04S09GenericCRUDController?t=1520599773 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA04S09GenericCRUDController "Attach an image or document to this topic")  

<span id="AnA04S09GenericCRUDController"></span> [AnA04S09GenericCRUDController](AnA04S09GenericCRUDController)
===============================================================================================================

<span id="edittable1"></span>

|                        |                                                                |
|------------------------|----------------------------------------------------------------|
| Story summary          | Generic CRUD Controller                                        |
| Iteration              | [AnA04Architecture](AnA04Architecture)                         |
| FEA                    | [AnA04S09GenericCRUDController](AnA04S09GenericCRUDController) |
| Story Lead             |                                                                |
| Next Story             |                                                                |
| Passed acceptance test | No                                                             |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Create_a_new_class_BaseCRUDContr"></span> Create a new class `BaseCRUDController`

New class to share common behaviour in controllers. Specially to specify window title due to [AnA08S14ShowInformationEditedEntity](AnA08S14ShowInformationEditedEntity)

<span id="TasK2"></span>

#### <span id="Modify_CRUD_controllers_to_use_n"></span> Modify CRUD controllers to use new class `BaseCRUDController`

-   Modify CRUD controller of following entities to extend `BaseCRUDController` removing all the unneeded stuff that is already in base class:
    -   ~~Worker~~ - It shares the same controller with VirtualWorker and makes more difficult to apply the refactorization
    -   ~~VirtualWorker~~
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

### <span id="User_stories"></span> User stories

-   [ItEr75S13GenericCRUDController](ItEr75S13GenericCRUDController)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA04S09GenericCRUDController?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA04S09GenericCRUDController?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA04S09GenericCRUDController?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA04S09GenericCRUDController?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA04S09GenericCRUDController?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA04S09GenericCRUDController?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA04S09GenericCRUDController?sortcol=6;table=2;up=0#sorted_table "Sort by this column")       | [Task Name](AnA04S09GenericCRUDController?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](AnA04S09GenericCRUDController?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA04S09GenericCRUDController?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA04S09GenericCRUDController?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Task                                                                                             | 5                                                                                              | 5                                                                                                | 0                                                                                                | Low                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                     | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | [Create a new class BaseCRUDController](AnA04S09GenericCRUDController#TasK1)                         |                                                                                                       |                                                                                                         |                                                                                                      |
| Task                                                                                             | 30                                                                                             | 30                                                                                               | 0                                                                                                | Low                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                     | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | [Modify CRUD controllers to use new class BaseCRUDController](AnA04S09GenericCRUDController#TasK2)   |                                                                                                       |                                                                                                         |                                                                                                      |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA04S09GenericCRUDController?sortcol=0;table=3;up=0#sorted_table "Sort by this column")            | [Spent in XpTracker](AnA04S09GenericCRUDController?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA04S09GenericCRUDController?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA04S09GenericCRUDController?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | 5                                                                                                             | 0                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                              |
| [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | 30                                                                                                            | 0                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                              |
| Total                                                                                                      | 35                                                                                                            | 0                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                              |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
