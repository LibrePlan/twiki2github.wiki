<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA08S11ImproveBandboxFinders](AnA08S11ImproveBandboxFinders "Topic revision: 4 (04 Nov 2011 - 13:16:47)") (04 Nov 2011, [SusanaMontes](/twiki/bin/view/Main/SusanaMontes))[Edit](AnA08S11ImproveBandboxFinders?t=1520599785 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA08S11ImproveBandboxFinders "Attach an image or document to this topic")  

<span id="AnA08S11ImproveBandboxFinders"></span> [AnA08S11ImproveBandboxFinders](AnA08S11ImproveBandboxFinders)
===============================================================================================================

<span id="edittable1"></span>

|                        |                                                                |
|------------------------|----------------------------------------------------------------|
| Story summary          | Improve regibility of bandbox finders                          |
| Iteration              | [AnA08Usability](AnA08Usability)                               |
| FEA                    | [AnA08S11ImproveBandboxFinders](AnA08S11ImproveBandboxFinders) |
| Story Lead             |                                                                |
| Next Story             |                                                                |
| Passed acceptance test | No                                                             |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Change_the_format_of_the_matchin"></span> Change the format of the matching results of a search

Change the format in which are shown the results in the bandbox finders which are used in several parts of the appliation.

These bandbox finders are the ones used to search criteria, labels and resources.

In these bandboxes currently there are two columns. A first column to show the type of entity and the second one to show the data of the entity. Now the change we want to introduce is to show in the first column the data of the entity and in the second one the type of entity. This order is better because peolple reads from left to right.

The format for each entity type will be the following:

***Criterion***

-   First column: *CriterionName* ( *CriterionTypeName* )
-   Second column: Criterion ( *TypeOfCriterionType* )

*CriterionName*: Name of the criterion. The string which matches the search term. *CriterionTypeName*: The name of the criterion type. *TypeOfCriterionType*: Two possible words here. *Machine* or *Worker*.

***Label***

-   First column: *LabelName* ( *LabelNameType* )
-   Second column: Label

***Worker***

-   First column: *Surname, Name*
-   Second column: Resource ( Worker )

***Machine***

-   First column: *Machine name*
-   Second column: Resource (Machine)

Places identified where it is needed to change this are:

-   Workers: Filter by criterion
-   Machines: Filter by criterion
-   Project list: Filters by label and criterion
-   Non limiting Allocation: Filter by criterion, no limiting worker.
-   Non limiting Allocation: Filter by criterion, limiting resource
-   Reports
-   Work reports.
-   Gantt filtering
-   WBS assigment of criteria

### <span id="Tasks_in_this_story"></span> Tasks in this story

-   [ItEr75S09ImproveBandboxFinders](ItEr75S09ImproveBandboxFinders)

<span id="edittable2"></span>

| [Tasks](AnA08S11ImproveBandboxFinders?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA08S11ImproveBandboxFinders?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA08S11ImproveBandboxFinders?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA08S11ImproveBandboxFinders?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA08S11ImproveBandboxFinders?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA08S11ImproveBandboxFinders?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA08S11ImproveBandboxFinders?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA08S11ImproveBandboxFinders?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](AnA08S11ImproveBandboxFinders?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA08S11ImproveBandboxFinders?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA08S11ImproveBandboxFinders?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Task                                                                                             | 5                                                                                              | 16                                                                                               | 0                                                                                                | Low                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                     | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                    | [Change the format of the matching results of a search](AnA08S11ImproveBandboxFinders#TasK1)         |                                                                                                       |                                                                                                         |                                                                                                      |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA08S11ImproveBandboxFinders?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](AnA08S11ImproveBandboxFinders?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA08S11ImproveBandboxFinders?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA08S11ImproveBandboxFinders?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                               | 16                                                                                                            | 0                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                              |
| Total                                                                                           | 16                                                                                                            | 0                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                              |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
