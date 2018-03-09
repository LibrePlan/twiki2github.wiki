<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA12S01AllowExportOneEntity](AnA12S01AllowExportOneEntity "Topic revision: 5 (20 Aug 2012 - 09:52:46)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](AnA12S01AllowExportOneEntity?t=1520599793 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA12S01AllowExportOneEntity "Attach an image or document to this topic")  

<span id="AnA12S01AllowExportOneEntity"></span> [AnA12S01AllowExportOneEntity](AnA12S01AllowExportOneEntity)
============================================================================================================

<span id="edittable1"></span>

|                        |                                                              |
|------------------------|--------------------------------------------------------------|
| Story summary          | Allow Export One Entity                                      |
| Iteration              | [AnA12WebServices](AnA12WebServices)                         |
| FEA                    | [AnA12S01AllowExportOneEntity](AnA12S01AllowExportOneEntity) |
| Story Lead             |                                                              |
| Next Story             |                                                              |
| Passed acceptance test | No                                                           |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Add_export_operation_for_just_on"></span> Add export operation for just one entity

Currently LibrePlan web services export all entities of each `IntegrationEntity` when you call export service.

This task is intended to add a new `GET` method in services for all `IntegrationEntity` in order to return just one item passing as parameter the entity code.

It's going to be needed modify the different web services adding a new method with something similar to the following lines:

        @GET
        @Path("/{code}/")
        public EntityDTO getEntity(@PathParam("code") String code) {
            return new EntityDTO(findByCode(code));
        }

The method `findByCode` should be implemented in the generic classes and DAOs used in web services implementation. In order to avoid repeat the same stuff in all the classes.

<span id="TasK2"></span>

#### <span id="Add_support_to_export_scripts"></span> Add support to export scripts

Once web services have support to export just one entity we should modify export scripts inside `scripts/rest-clients/` to have a new optional argument (entity code) in order to test the new methods.

### <span id="User_stories"></span> User stories

-   [ItEr75S12AllowExportOneEntity](ItEr75S12AllowExportOneEntity)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA12S01AllowExportOneEntity?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA12S01AllowExportOneEntity?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA12S01AllowExportOneEntity?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA12S01AllowExportOneEntity?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA12S01AllowExportOneEntity?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA12S01AllowExportOneEntity?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA12S01AllowExportOneEntity?sortcol=6;table=2;up=0#sorted_table "Sort by this column")        | [Task Name](AnA12S01AllowExportOneEntity?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](AnA12S01AllowExportOneEntity?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA12S01AllowExportOneEntity?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA12S01AllowExportOneEntity?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Task                                                                                            | 15                                                                                            | 6                                                                                               | 0                                                                                               | Low                                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                      | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | [Add export operation for just one entity](AnA12S01AllowExportOneEntity#TasK1)                      |                                                                                                      |                                                                                                        |                                                                                                     |
| Task                                                                                            | 4                                                                                             | 4                                                                                               | 0                                                                                               | Low                                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                      | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | [Add export operation for just one entity](AnA12S01AllowExportOneEntity#TasK1)                      |                                                                                                      |                                                                                                        |                                                                                                     |
| Task                                                                                            | 10                                                                                            | 3                                                                                               | 0                                                                                               | Low                                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                      | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | [Add support to export scripts](AnA12S01AllowExportOneEntity#TasK2)                                 |                                                                                                      |                                                                                                        |                                                                                                     |
| Task                                                                                            | 1                                                                                             | 1                                                                                               | 0                                                                                               | Low                                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                      | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | [Add support to export scripts](AnA12S01AllowExportOneEntity#TasK2)                                 |                                                                                                      |                                                                                                        |                                                                                                     |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA12S01AllowExportOneEntity?sortcol=0;table=3;up=0#sorted_table "Sort by this column")             | [Spent in XpTracker](AnA12S01AllowExportOneEntity?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA12S01AllowExportOneEntity?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA12S01AllowExportOneEntity?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino), [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) | 9                                                                                                            | 0                                                                                                            | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                             |
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                              | 5                                                                                                            | 0                                                                                                            | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                             |
| Total                                                                                                      | 14                                                                                                           | 0                                                                                                            | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                             |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
