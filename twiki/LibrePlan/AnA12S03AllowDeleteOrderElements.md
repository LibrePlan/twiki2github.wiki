<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA12S03AllowDeleteOrderElements](AnA12S03AllowDeleteOrderElements "Topic revision: 1 (05 Nov 2012 - 10:14:14)") (05 Nov 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](AnA12S03AllowDeleteOrderElements?t=1520599793 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA12S03AllowDeleteOrderElements "Attach an image or document to this topic")  

<span id="AnA12S03AllowDeleteOrderElements"></span> [AnA12S03AllowDeleteOrderElements](AnA12S03AllowDeleteOrderElements)
========================================================================================================================

<span id="edittable1"></span>

|                        |                                                                      |
|------------------------|----------------------------------------------------------------------|
| Story summary          | Allow Delete Order Elements From Web Services                        |
| Iteration              | [AnA12WebServices](AnA12WebServices)                                 |
| FEA                    | [AnA12S03AllowDeleteOrderElements](AnA12S03AllowDeleteOrderElements) |
| Story Lead             |                                                                      |
| Next Story             |                                                                      |
| Passed acceptance test | No                                                                   |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Add_delete_operation_for_order_e"></span> Add delete operation for order elements from web services

The behavior of the DELETE operation in [LibrePlan](LibrePlan) that will be implemented will be the next one:

-   It will delete the order element in the WBS and all its associated configuration: criteria requirements, label assignments, progress measurements, quality forms and material requirements.
-   It will delete the task in the planning if the order element to remove is a planning point or if it is an ancestor of a planning point.
-   It will erase the incoming dependencies to the task in the Gantt and the outgoing dependencies too.
-   If the order element to remove in the WBS has children elements (it is a WBS container), the service will delete them in cascade.
-   If the order element to delete is inside a container and is its only child, we will convert the container in an order line. A container cannot be empty, it has to have always inner tasks.
-   If the order element to delete is the project order (the root WBS element) all the project will be removed.

As validation condition, the DELETE order web service will throw an error message in the order element to delete or one of its children has time tracked (work hours have been tallied as devoted or) or expenses.

### <span id="User_stories"></span> User stories

-   [ItEr77S13AllowDeleteOrderElements](ItEr77S13AllowDeleteOrderElements)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA12S03AllowDeleteOrderElements?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA12S03AllowDeleteOrderElements?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA12S03AllowDeleteOrderElements?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA12S03AllowDeleteOrderElements?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA12S03AllowDeleteOrderElements?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA12S03AllowDeleteOrderElements?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA12S03AllowDeleteOrderElements?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA12S03AllowDeleteOrderElements?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](AnA12S03AllowDeleteOrderElements?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA12S03AllowDeleteOrderElements?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA12S03AllowDeleteOrderElements?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Task                                                                                                | 7                                                                                                 | 7                                                                                                   | 0                                                                                                   | Low                                                                                                | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                          | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                           | [Add delete operation for order elements from web services](AnA12S03AllowDeleteOrderElements#TasK1)     |                                                                                                          |                                                                                                            |                                                                                                         |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
