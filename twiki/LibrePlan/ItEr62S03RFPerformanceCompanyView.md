<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr62S03RFPerformanceCompanyView](ItEr62S03RFPerformanceCompanyView "Topic revision: 5 (19 Oct 2010 - 10:07:59)") (19 Oct 2010, [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde))[Edit](ItEr62S03RFPerformanceCompanyView?t=1520599817 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr62S03RFPerformanceCompanyView "Attach an image or document to this topic")  

<span id="ItEr62S03RFPerformanceCompanyVie"></span> [ItEr62S03RFPerformanceCompanyView](ItEr62S03RFPerformanceCompanyView)
==========================================================================================================================

<span id="edittable1"></span>

|                        |                                                                        |
|------------------------|------------------------------------------------------------------------|
| Story summary          | Performance company view                                               |
| Iteration              | [ItEr62week41To43](ItEr62week41To43)                                   |
| FEA                    | [ItEr62S03RFPerformanceCompanyView](ItEr62S03RFPerformanceCompanyView) |
| Story Lead             |                                                                        |
| Next Story             |                                                                        |
| Passed acceptance test | No                                                                     |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Finally, snapshots for both charts (resource load and earned value) were implemented. The reason is that both needed related data, so after implementing the snapshot for load chart, there wasn't a noticeable improvement because data were loaded to calculate the earned value chart anyway.

Once finished the implementation, the time spent displaying the chart decreased from 9.9 s to 135 ms, which is an amazing improvement ![smile](/twiki/pub/TWiki/SmiliesPlugin/smile.gif "smile") .

-- [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde) - 15 Oct 2010

I spent some extra time rebasing the patches, since there were some deep changes in the application which conflicted with mine.

-- [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde) - 19 Oct 2010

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

| [Tasks](ItEr62S03RFPerformanceCompanyView?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr62S03RFPerformanceCompanyView?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr62S03RFPerformanceCompanyView?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr62S03RFPerformanceCompanyView?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr62S03RFPerformanceCompanyView?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr62S03RFPerformanceCompanyView?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr62S03RFPerformanceCompanyView?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr62S03RFPerformanceCompanyView?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr62S03RFPerformanceCompanyView?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr62S03RFPerformanceCompanyView?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr62S03RFPerformanceCompanyView?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Task                                                                                                 | 14                                                                                                 | 24.75                                                                                                | 0                                                                                                    | Low                                                                                                 | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                         | [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde)                                                    | [Snapshot to calculate the load chart in company view](AnA03RFPerformanceCompanyView#TasK2)              |                                                                                                           |                                                                                                             |                                                                                                          |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr62S03RFPerformanceCompanyView?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr62S03RFPerformanceCompanyView?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr62S03RFPerformanceCompanyView?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr62S03RFPerformanceCompanyView?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde)                                               | 24.75                                                                                                             | 0                                                                                                                 | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                  |
| Total                                                                                               | 24.75                                                                                                             | 0                                                                                                                 | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                  |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
