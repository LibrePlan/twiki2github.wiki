<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr76S23ImproveFilteringArea](ItEr76S23ImproveFilteringArea "Topic revision: 4 (20 Aug 2012 - 09:50:18)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr76S23ImproveFilteringArea?t=1520599876 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr76S23ImproveFilteringArea "Attach an image or document to this topic")  

<span id="ItEr76S23ImproveFilteringArea"></span> [ItEr76S23ImproveFilteringArea](ItEr76S23ImproveFilteringArea)
===============================================================================================================

<span id="edittable1"></span>

|                        |                                                                |
|------------------------|----------------------------------------------------------------|
| Story summary          | Improve filtering area in resource load view                   |
| Iteration              | [ItEr76Week01To33](ItEr76Week01To33)                           |
| FEA                    | [ItEr76S23ImproveFilteringArea](ItEr76S23ImproveFilteringArea) |
| Story Lead             |                                                                |
| Next Story             |                                                                |
| Passed acceptance test | No                                                             |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Added the possibility to filter by criteria in the bandbox search.

This was using a finder called `WorkerMultipleFiltersFinder` that has been changed and renamed to `ResourceFilterEnumByResourceAndCriterion`.

Moreover, previous finder only look for Workers but the new one look for any kind of Resource (Worker, Machine and VirtualWorker).

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 11 Apr 2012

Now you don't need to click the filter button as the event listener has been added to the bandbox too. So, the **filter button has been removed** as it was not useful (nothing changes after click it as filter was already applied while selecting the options).

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 13 Apr 2012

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

| [Tasks](ItEr76S23ImproveFilteringArea?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr76S23ImproveFilteringArea?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr76S23ImproveFilteringArea?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr76S23ImproveFilteringArea?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr76S23ImproveFilteringArea?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr76S23ImproveFilteringArea?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr76S23ImproveFilteringArea?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr76S23ImproveFilteringArea?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                                           | [Start Date](ItEr76S23ImproveFilteringArea?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr76S23ImproveFilteringArea?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr76S23ImproveFilteringArea?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Task                                                                                             | 5                                                                                              | 5.75                                                                                             | 0                                                                                                | Low                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                     | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                        | [Implement new filtering option in resource load view (company and per project) in show by resources mode](AnA09S02ImproveFilteringArea#TasK1) |                                                                                                       |                                                                                                         |                                                                                                      |
| Task                                                                                             | 3                                                                                              | 0.5                                                                                              | 0                                                                                                | Low                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                     | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                        | [Change the order and labels of the filtering area](AnA09S02ImproveFilteringArea#TasK2)                                                        |                                                                                                       |                                                                                                         |                                                                                                      |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr76S23ImproveFilteringArea?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr76S23ImproveFilteringArea?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr76S23ImproveFilteringArea?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr76S23ImproveFilteringArea?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                   | 6.25                                                                                                          | 0                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                              |
| Total                                                                                           | 6.25                                                                                                          | 0                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                              |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
