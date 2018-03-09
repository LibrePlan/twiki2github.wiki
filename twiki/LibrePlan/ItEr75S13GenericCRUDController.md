<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr75S13GenericCRUDController](ItEr75S13GenericCRUDController "Topic revision: 7 (03 Jan 2012 - 13:16:57)") (03 Jan 2012, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](ItEr75S13GenericCRUDController?t=1520599859 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr75S13GenericCRUDController "Attach an image or document to this topic")  

<span id="ItEr75S13GenericCRUDController"></span> [ItEr75S13GenericCRUDController](ItEr75S13GenericCRUDController)
==================================================================================================================

<span id="edittable1"></span>

|                        |                                                                  |
|------------------------|------------------------------------------------------------------|
| Story summary          | Generic CRUD Controller                                          |
| Iteration              | [ItEr75week25To52](ItEr75week25To52)                             |
| FEA                    | [ItEr75S13GenericCRUDController](ItEr75S13GenericCRUDController) |
| Story Lead             |                                                                  |
| Next Story             |                                                                  |
| Passed acceptance test | No                                                               |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Implemented `BaseCRUDController` and moved a lot of stuff to there.

Adapted `LabelTypeCRUDController` in order to extend `BaseCRUDController` as first example.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 06 Jul 2011

Used `BaseCRUDController` for exception days and machines. Detected that it's not possible to use it directly for workers, because of it's sharing controller with virtual workers.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 07 Jul 2011

Finally not all the classes were adapted to `BaseCRUDController` because of different issues (you can read more info at [ItEr75S14ShowInformationEditedEntity](ItEr75S14ShowInformationEditedEntity)).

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

| [Tasks](ItEr75S13GenericCRUDController?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr75S13GenericCRUDController?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr75S13GenericCRUDController?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr75S13GenericCRUDController?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr75S13GenericCRUDController?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr75S13GenericCRUDController?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr75S13GenericCRUDController?sortcol=6;table=2;up=0#sorted_table "Sort by this column")      | [Task Name](ItEr75S13GenericCRUDController?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr75S13GenericCRUDController?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr75S13GenericCRUDController?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr75S13GenericCRUDController?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| Task                                                                                              | 5                                                                                               | 8                                                                                                 | 0                                                                                                 | Low                                                                                              | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                      | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | [Create a new class BaseCRUDController](AnA04S09GenericCRUDController#TasK1)                          |                                                                                                        |                                                                                                          | 0                                                                                                     |
| Task                                                                                              | 30                                                                                              | 30                                                                                                | 0                                                                                                 | Low                                                                                              | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                      | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | [Modify CRUD controllers to use new class BaseCRUDController](AnA04S09GenericCRUDController#TasK2)    |                                                                                                        |                                                                                                          |                                                                                                       |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr75S13GenericCRUDController?sortcol=0;table=3;up=0#sorted_table "Sort by this column")           | [Spent in XpTracker](ItEr75S13GenericCRUDController?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr75S13GenericCRUDController?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr75S13GenericCRUDController?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | 8                                                                                                              | 0                                                                                                              | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                               |
| [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | 30                                                                                                             | 0                                                                                                              | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                               |
| Total                                                                                                      | 38                                                                                                             | 0                                                                                                              | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                               |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
