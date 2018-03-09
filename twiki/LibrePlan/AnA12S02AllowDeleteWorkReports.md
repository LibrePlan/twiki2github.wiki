<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA12S02AllowDeleteWorkReports](AnA12S02AllowDeleteWorkReports "Topic revision: 1 (27 Aug 2012 - 09:11:55)") (27 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](AnA12S02AllowDeleteWorkReports?t=1520599793 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA12S02AllowDeleteWorkReports "Attach an image or document to this topic")  

<span id="AnA12S02AllowDeleteWorkReports"></span> [AnA12S02AllowDeleteWorkReports](AnA12S02AllowDeleteWorkReports)
==================================================================================================================

<span id="edittable1"></span>

|                        |                                                                  |
|------------------------|------------------------------------------------------------------|
| Story summary          | Allow Delete Work Reports From Web Services                      |
| Iteration              | [AnA12WebServices](AnA12WebServices)                             |
| FEA                    | [AnA12S02AllowDeleteWorkReports](AnA12S02AllowDeleteWorkReports) |
| Story Lead             |                                                                  |
| Next Story             |                                                                  |
| Passed acceptance test | No                                                               |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Add_delete_operation_for_work_re"></span> Add delete operation for work reports and work report lines from web services

The feature to implement will be to include a DELETE HTTP operation to erase work report and work report lines:

-   There will be two new web services:
    -   One for deleting whole work reports
    -   Other to delete a specific work report line inside a work report

<!-- -->

-   Both web services will have as parameter the external code of the entity to erase

<!-- -->

-   If the entity is found, it will be deleted. On the contrary, if the entity does not exist, a 404 status code will be returned.

### <span id="User_stories"></span> User stories

-   [ItEr77S06AllowDeleteWorkReports](ItEr77S06AllowDeleteWorkReports)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA12S02AllowDeleteWorkReports?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA12S02AllowDeleteWorkReports?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA12S02AllowDeleteWorkReports?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA12S02AllowDeleteWorkReports?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA12S02AllowDeleteWorkReports?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA12S02AllowDeleteWorkReports?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA12S02AllowDeleteWorkReports?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA12S02AllowDeleteWorkReports?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                 | [Start Date](AnA12S02AllowDeleteWorkReports?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA12S02AllowDeleteWorkReports?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA12S02AllowDeleteWorkReports?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| Task                                                                                              | 5                                                                                               | 5                                                                                                 | 0                                                                                                 | Low                                                                                              | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                        | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                         | [Add delete operation for work reports and work report lines from web services](AnA12S02AllowDeleteWorkReports#TasK1) |                                                                                                        |                                                                                                          |                                                                                                       |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
