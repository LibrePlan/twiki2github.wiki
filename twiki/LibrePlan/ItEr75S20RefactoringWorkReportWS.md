<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr75S20RefactoringWorkReportWS](ItEr75S20RefactoringWorkReportWS "Topic revision: 5 (03 Jan 2012 - 13:16:57)") (03 Jan 2012, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](ItEr75S20RefactoringWorkReportWS?t=1520599863 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr75S20RefactoringWorkReportWS "Attach an image or document to this topic")  

<span id="ItEr75S20RefactoringWorkReportWS"></span> [ItEr75S20RefactoringWorkReportWS](ItEr75S20RefactoringWorkReportWS)
========================================================================================================================

<span id="edittable1"></span>

|                        |                                                                      |
|------------------------|----------------------------------------------------------------------|
| Story summary          | Refactoring Work Report Web Service                                  |
| Iteration              | [ItEr75week25To52](ItEr75week25To52)                                 |
| FEA                    | [ItEr75S20RefactoringWorkReportWS](ItEr75S20RefactoringWorkReportWS) |
| Story Lead             |                                                                      |
| Next Story             |                                                                      |
| Passed acceptance test | No                                                                   |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

At the end the implementation is made with an interface IBindingOrderElementStrategy[?](IBindingOrderElementStrategy?topicparent=LibrePlan.ItEr75S20RefactoringWorkReportWS "Create this topic") , that must be implementated with some strategy.

At this time there is an Strategy that allows only one OrderElement[?](OrderElement?topicparent=LibrePlan.ItEr75S20RefactoringWorkReportWS "Create this topic") for each WorkReportLine[?](WorkReportLine?topicparent=LibrePlan.ItEr75S20RefactoringWorkReportWS "Create this topic") .

Now, both WorkReport[?](WorkReport?topicparent=LibrePlan.ItEr75S20RefactoringWorkReportWS "Create this topic") and WorkReportLine[?](WorkReportLine?topicparent=LibrePlan.ItEr75S20RefactoringWorkReportWS "Create this topic") implement an interface called IWorkReportsElements[?](IWorkReportsElements?topicparent=LibrePlan.ItEr75S20RefactoringWorkReportWS "Create this topic") -also this was made for their corresponding DTOs-, with this, the strategy uses IWorkReportsElements[?](IWorkReportsElements?topicparent=LibrePlan.ItEr75S20RefactoringWorkReportWS "Create this topic") and could serve for both kind of objects.

-- [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) - 02 Sep 2011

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

| [Tasks](ItEr75S20RefactoringWorkReportWS?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr75S20RefactoringWorkReportWS?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr75S20RefactoringWorkReportWS?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr75S20RefactoringWorkReportWS?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr75S20RefactoringWorkReportWS?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr75S20RefactoringWorkReportWS?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr75S20RefactoringWorkReportWS?sortcol=6;table=2;up=0#sorted_table "Sort by this column")   | [Task Name](ItEr75S20RefactoringWorkReportWS?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr75S20RefactoringWorkReportWS?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr75S20RefactoringWorkReportWS?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr75S20RefactoringWorkReportWS?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Task                                                                                                | 3                                                                                                 | 9                                                                                                   | 0                                                                                                   | Low                                                                                                | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                        | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) | [Abstract strategy to associate order element](AnA05S09RefactoringWorkReportWS#TasK1)                   | 31/08/2011                                                                                               | 01/09/2011                                                                                                 | 02/09/2011                                                                                              |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr75S20RefactoringWorkReportWS?sortcol=0;table=3;up=0#sorted_table "Sort by this column")        | [Spent in XpTracker](ItEr75S20RefactoringWorkReportWS?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr75S20RefactoringWorkReportWS?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr75S20RefactoringWorkReportWS?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) | 9                                                                                                                | 0                                                                                                                | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                 |
| Total                                                                                                     | 9                                                                                                                | 0                                                                                                                | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                 |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
