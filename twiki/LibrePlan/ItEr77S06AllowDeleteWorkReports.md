<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr77S06AllowDeleteWorkReports](ItEr77S06AllowDeleteWorkReports "Topic revision: 2 (27 Aug 2012 - 11:10:27)") (27 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr77S06AllowDeleteWorkReports?t=1520599881 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr77S06AllowDeleteWorkReports "Attach an image or document to this topic")  

<span id="ItEr77S06AllowDeleteWorkReports"></span> [ItEr77S06AllowDeleteWorkReports](ItEr77S06AllowDeleteWorkReports)
=====================================================================================================================

<span id="edittable1"></span>

|                        |                                                                    |
|------------------------|--------------------------------------------------------------------|
| Story summary          | Allow Delete Work Reports From Web Services                        |
| Iteration              | [ItEr77Week34To44](ItEr77Week34To44)                               |
| FEA                    | [ItEr77S06AllowDeleteWorkReports](ItEr77S06AllowDeleteWorkReports) |
| Story Lead             |                                                                    |
| Next Story             |                                                                    |
| Passed acceptance test | No                                                                 |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Implemented 2 new methods in `WorkReportServiceREST` to remove a work report or a work report line.

Configured properly Spring security to allow DELETE requests for `wswriter` user.

Added scripts to test the new methods:

-   `scripts/rest-clients/remove-work-report-line.sh`
-   `scripts/rest-clients/remove-work-report.sh`

Updated web services documentation.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 27 Aug 2012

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

| [Tasks](ItEr77S06AllowDeleteWorkReports?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr77S06AllowDeleteWorkReports?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr77S06AllowDeleteWorkReports?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr77S06AllowDeleteWorkReports?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr77S06AllowDeleteWorkReports?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr77S06AllowDeleteWorkReports?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr77S06AllowDeleteWorkReports?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr77S06AllowDeleteWorkReports?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                | [Start Date](ItEr77S06AllowDeleteWorkReports?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr77S06AllowDeleteWorkReports?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr77S06AllowDeleteWorkReports?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| Task                                                                                               | 5                                                                                                | 2.75                                                                                               | 0                                                                                                  | Low                                                                                               | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                         | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                          | [Add delete operation for work reports and work report lines from web services](AnA12S02AllowDeleteWorkReports#TasK1) |                                                                                                         |                                                                                                           |                                                                                                        |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
