<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr75S04BugFixing](ItEr75S04BugFixing "Topic revision: 22 (28 Mar 2012 - 11:06:24)") (28 Mar 2012, [SusanaMontes](/twiki/bin/view/Main/SusanaMontes))[Edit](ItEr75S04BugFixing?t=1520599856 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr75S04BugFixing "Attach an image or document to this topic")  

<span id="ItEr75S04BugFixing"></span> [ItEr75S04BugFixing](ItEr75S04BugFixing)
==============================================================================

<span id="edittable1"></span>

|                        |                                          |
|------------------------|------------------------------------------|
| Story summary          | Bug fixing                               |
| Iteration              | [ItEr75week25To52](ItEr75week25To52)     |
| FEA                    | [ItEr75S04BugFixing](ItEr75S04BugFixing) |
| Story Lead             |                                          |
| Next Story             |                                          |
| Passed acceptance test | No                                       |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Functional review of calendar patches

-- [JavierMoran](/twiki/bin/view/Main/JavierMoran) - 23 Jun 2011

Testing patches about language settings

-- [JavierMoran](/twiki/bin/view/Main/JavierMoran) - 24 Jun 2011

Testing ZK5 merge. List of fixes: [AnA05S07MigrationZK5\#TasK2](AnA05S07MigrationZK5#TasK2)

-- [JavierMoran](/twiki/bin/view/Main/JavierMoran) - 29 Jun 2011

Fixed issue with scroll in all windows without ZK5 (modifying `template.zul`).

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 30 Jun 2011

Fixed to use EffortDuration[?](EffortDuration?topicparent=LibrePlan.ItEr75S04BugFixing "Create this topic") in JasperReports[?](JasperReports?topicparent=LibrePlan.ItEr75S04BugFixing "Create this topic") . To do this we must implement an Scriptlet used in each jrxml, where we must put the methods to convert from EffortDuration[?](EffortDuration?topicparent=LibrePlan.ItEr75S04BugFixing "Create this topic") to one of the allowed jrxml data types (String, BigDecimal[?](BigDecimal?topicparent=LibrePlan.ItEr75S04BugFixing "Create this topic") , Long, Integer...). We make the calculations in this Scriptlet classes, which are suffixed with "Scriptlet" in reports package.

-- [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) - 15 Sep 2011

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

| [Tasks](ItEr75S04BugFixing?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr75S04BugFixing?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr75S04BugFixing?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr75S04BugFixing?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr75S04BugFixing?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr75S04BugFixing?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr75S04BugFixing?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr75S04BugFixing?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr75S04BugFixing?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr75S04BugFixing?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr75S04BugFixing?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Task                                                                                  | 50                                                                                  | 313.25                                                                                | 0                                                                                     | Low                                                                                  | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                          | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                             | Bug fixing                                                                                |                                                                                            |                                                                                              |                                                                                           |
| Task                                                                                  | 50                                                                                  | 50                                                                                    | 0                                                                                     | Low                                                                                  | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                          | [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez)                                       | Bug fixing                                                                                |                                                                                            |                                                                                              |                                                                                           |
| Task                                                                                  | 50                                                                                  | 55                                                                                    | 0                                                                                     | Low                                                                                  | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                          | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                         | Bug fixing                                                                                |                                                                                            |                                                                                              |                                                                                           |
| Task                                                                                  | 25                                                                                  | 25                                                                                    | 0                                                                                     | Low                                                                                  | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                          | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                           | Bug fixing                                                                                |                                                                                            |                                                                                              |                                                                                           |
| Task                                                                                  | 25                                                                                  | 25                                                                                    | 0                                                                                     | Low                                                                                  | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                          | [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino)                                 | Bug fixing                                                                                |                                                                                            |                                                                                              |                                                                                           |
| Task                                                                                  | 0                                                                                   | 156.25                                                                                | 0                                                                                     | Low                                                                                  | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                          | [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde)                                     | Bug fixing                                                                                |                                                                                            |                                                                                              |                                                                                           |
| Task                                                                                  | 40                                                                                  | 8                                                                                     | 0                                                                                     | Low                                                                                  | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                          | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                           | Application testing                                                                       |                                                                                            |                                                                                              |                                                                                           |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr75S04BugFixing?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr75S04BugFixing?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr75S04BugFixing?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr75S04BugFixing?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|--------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                        | 313.25                                                                                             | 0                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                   |
| [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                      | 25                                                                                                 | 0                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                   |
| [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez)                                  | 50                                                                                                 | 0                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                   |
| [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                    | 55                                                                                                 | 0                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                   |
| [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino)                            | 25                                                                                                 | 0                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                   |
| [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                      | 8                                                                                                  | 0                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                   |
| [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde)                                | 156.25                                                                                             | 0                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                   |
| Total                                                                                | 632.5                                                                                              | 0                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                   |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
