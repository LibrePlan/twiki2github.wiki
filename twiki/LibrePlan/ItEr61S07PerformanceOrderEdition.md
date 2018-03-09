<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr61S07PerformanceOrderEdition](ItEr61S07PerformanceOrderEdition "Topic revision: 4 (01 Oct 2010 - 17:22:36)") (01 Oct 2010, [JoseMariaCasanova](/twiki/bin/view/Main/JoseMariaCasanova))[Edit](ItEr61S07PerformanceOrderEdition?t=1520599815 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr61S07PerformanceOrderEdition "Attach an image or document to this topic")  

<span id="ItEr61S07PerformanceOrderEdition"></span> [ItEr61S07PerformanceOrderEdition](ItEr61S07PerformanceOrderEdition)
========================================================================================================================

<span id="edittable1"></span>

|                        |                                                                      |
|------------------------|----------------------------------------------------------------------|
| Story summary          | Performance improvements in order edition                            |
| Iteration              | [ItEr61week38To40](ItEr61week38To40)                                 |
| FEA                    | [ItEr61S07PerformanceOrderEdition](ItEr61S07PerformanceOrderEdition) |
| Story Lead             |                                                                      |
| Next Story             |                                                                      |
| Passed acceptance test | No                                                                   |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

There was a considerable bottleneck related to validation when an Order is saved. For each order, there is a constraint checking that validates none each HoursGroup[?](HoursGroup?topicparent=LibrePlan.ItEr61S07PerformanceOrderEdition "Create this topic") .code is unique. This is done for each OrderElement[?](OrderElement?topicparent=LibrePlan.ItEr61S07PerformanceOrderEdition "Create this topic") within an Order, when it should be a big improvement to do all this checking in one pass. To do that, it's necessary to move this validation to *OrderModel*. This approach has being already done for *OrderElement.code*.

This change implies that is necessary to add this checking to *OrderElementService* too.

The entity *HoursGroup* extends now from *IntegrationEntity*.

**Delay Causes**

**Final or Pending Considerations**

### <span id="Entregables_de_c_digo"></span> Entregables de código

%RPSHOWGITCOMMITS%

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](ItEr61S07PerformanceOrderEdition?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr61S07PerformanceOrderEdition?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr61S07PerformanceOrderEdition?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr61S07PerformanceOrderEdition?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr61S07PerformanceOrderEdition?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr61S07PerformanceOrderEdition?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr61S07PerformanceOrderEdition?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr61S07PerformanceOrderEdition?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                 | [Start Date](ItEr61S07PerformanceOrderEdition?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr61S07PerformanceOrderEdition?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr61S07PerformanceOrderEdition?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Task                                                                                                | 10                                                                                                | 9.25                                                                                                | 0                                                                                                   | Low                                                                                                | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                        | [DiegoPino](/twiki/bin/view/Main/DiegoPino)                                                             | [Change validation of unique order code and hours group from entity to XXXModel](AnA03S02PerformanceOrderEdition#TasK1) |                                                                                                          |                                                                                                            |                                                                                                         |

------------------------------------------------------------------------

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr61S07PerformanceOrderEdition?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr61S07PerformanceOrderEdition?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr61S07PerformanceOrderEdition?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr61S07PerformanceOrderEdition?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| [DiegoPino](/twiki/bin/view/Main/DiegoPino)                                                        | 9.25                                                                                                             | 0                                                                                                                | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                 |
| Total                                                                                              | 9.25                                                                                                             | 0                                                                                                                | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                 |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
