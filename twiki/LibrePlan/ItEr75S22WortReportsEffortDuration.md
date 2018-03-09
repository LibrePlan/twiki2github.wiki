<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr75S22WortReportsEffortDuration](ItEr75S22WortReportsEffortDuration "Topic revision: 7 (03 Jan 2012 - 17:35:13)") (03 Jan 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr75S22WortReportsEffortDuration?t=1520599863 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr75S22WortReportsEffortDuration "Attach an image or document to this topic")  

<span id="ItEr75S22WortReportsEffortDurati"></span> [ItEr75S22WortReportsEffortDuration](ItEr75S22WortReportsEffortDuration)
============================================================================================================================

<span id="edittable1"></span>

|                        |                                                                          |
|------------------------|--------------------------------------------------------------------------|
| Story summary          | Introduce Effort Duration in Work Reports                                |
| Iteration              | [ItEr75week25To52](ItEr75week25To52)                                     |
| FEA                    | [ItEr75S22WortReportsEffortDuration](ItEr75S22WortReportsEffortDuration) |
| Story Lead             |                                                                          |
| Next Story             |                                                                          |
| Passed acceptance test | No                                                                       |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Uploaded a patch with some TODOs. These TODOs refers to some calculations made rounding to hours instead of using minutes. It's better to review this first patch before going on with the new calculations minute-based.

-- [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) - 19 Aug 2011

Created a remote branch for this task called `work-reports-effort-duration`

Split patch by Nacho Díaz in some small patches:

-   Change to effort in WorkReportLine. Keeping methods `getNumHours() and setNumHours()`
-   Change UI to use EffortDurationPicker in work reports

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 31 Aug 2011

ManuelRego[?](ManuelRego?topicparent=LibrePlan.ItEr75S22WortReportsEffortDuration "Create this topic") merged the branch in master.

Maybe we could improve this implementation with the things told in this link: <http://sourceforge.net/mailarchive/message.php?msg_id=28060493>

-- [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) - 12 Sep 2011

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

| [Tasks](ItEr75S22WortReportsEffortDuration?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr75S22WortReportsEffortDuration?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr75S22WortReportsEffortDuration?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr75S22WortReportsEffortDuration?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr75S22WortReportsEffortDuration?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr75S22WortReportsEffortDuration?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr75S22WortReportsEffortDuration?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr75S22WortReportsEffortDuration?sortcol=7;table=2;up=0#sorted_table "Sort by this column")   | [Start Date](ItEr75S22WortReportsEffortDuration?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr75S22WortReportsEffortDuration?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr75S22WortReportsEffortDuration?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Task                                                                                                  | 20                                                                                                  | 49                                                                                                    | 0                                                                                                     | Low                                                                                                  | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                          | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                                           | [Modify the field numHours in WorkReportLine to be EffortDuration](AnA05S10WortReportsEffortDuration#TasK1) | 09/08/2011                                                                                                 |                                                                                                              | 09/09/2011                                                                                                |
| Task                                                                                                  | 20                                                                                                  | 2.25                                                                                                  | 0                                                                                                     | Low                                                                                                  | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                          | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                             | [Modify the field numHours in WorkReportLine to be EffortDuration](AnA05S10WortReportsEffortDuration#TasK1) |                                                                                                            |                                                                                                              |                                                                                                           |
| Task                                                                                                  | 20                                                                                                  | 0.5                                                                                                   | 0                                                                                                     | Low                                                                                                  | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                          | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                                           | [Create Liquibase configuration to migrate data](AnA05S10WortReportsEffortDuration#TasK2)                   | 09/08/2011                                                                                                 |                                                                                                              | 09/09/2011                                                                                                |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr75S22WortReportsEffortDuration?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr75S22WortReportsEffortDuration?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr75S22WortReportsEffortDuration?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr75S22WortReportsEffortDuration?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz)                                                      | 49.5                                                                                                               | 0                                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                   |
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                        | 2.25                                                                                                               | 0                                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                   |
| Total                                                                                                | 51.75                                                                                                              | 0                                                                                                                  | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                   |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
