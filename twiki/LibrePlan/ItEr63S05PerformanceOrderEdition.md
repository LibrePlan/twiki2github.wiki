<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr63S05PerformanceOrderEdition](ItEr63S05PerformanceOrderEdition "Topic revision: 2 (09 Nov 2010 - 09:06:45)") (09 Nov 2010, [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde))[Edit](ItEr63S05PerformanceOrderEdition?t=1520599821 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr63S05PerformanceOrderEdition "Attach an image or document to this topic")  

<span id="ItEr63S05PerformanceOrderEdition"></span> [ItEr63S05PerformanceOrderEdition](ItEr63S05PerformanceOrderEdition)
========================================================================================================================

<span id="edittable1"></span>

|                        |                                                                      |
|------------------------|----------------------------------------------------------------------|
| Story summary          | Increase performance in order edition window                         |
| Iteration              | [ItEr63week45To46](ItEr63week45To46)                                 |
| FEA                    | [ItEr63S05PerformanceOrderEdition](ItEr63S05PerformanceOrderEdition) |
| Story Lead             |                                                                      |
| Next Story             |                                                                      |
| Passed acceptance test | No                                                                   |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

After some trial-and-error, I found that the reason why the tree sends the full page instead of the affected event every time there is a modification: the option `mold="paging"`. When paging is activated, all the elements of the page are sent because ZK has to calculate which ones have to be shown and which not. Without paging there isn't such a problem because all elements are shown.

Since it could be very difficult to modify this behaviour, we decided to go for a different approach: remove most of the buttons in the operations row to speed up the rendering time of each row. They have been replaced by buttons on the top of the page, which act on the selected row.

-- [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde) - 09 Nov 2010

|     |     |
|-----|-----|
|     |     |

**Delay Causes**

**Final or Pending Considerations**

|     |     |
|-----|-----|
|     |     |

### <span id="Entregables_de_c_digo"></span> Entregables de código

%RPSHOWGITCOMMITS%

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](ItEr63S05PerformanceOrderEdition?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr63S05PerformanceOrderEdition?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr63S05PerformanceOrderEdition?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr63S05PerformanceOrderEdition?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr63S05PerformanceOrderEdition?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr63S05PerformanceOrderEdition?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr63S05PerformanceOrderEdition?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr63S05PerformanceOrderEdition?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr63S05PerformanceOrderEdition?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr63S05PerformanceOrderEdition?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr63S05PerformanceOrderEdition?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Task                                                                                                | 10                                                                                                | 8                                                                                                   | 0                                                                                                   | Low                                                                                                | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                        | [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde)                                                   | [Rendering of large orders with the tree widget.](AnA03S02PerformanceOrderEdition#TasK3)                |                                                                                                          |                                                                                                            |                                                                                                         |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr63S05PerformanceOrderEdition?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr63S05PerformanceOrderEdition?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr63S05PerformanceOrderEdition?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr63S05PerformanceOrderEdition?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde)                                              | 8                                                                                                                | 0                                                                                                                | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                 |
| Total                                                                                              | 8                                                                                                                | 0                                                                                                                | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                 |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
