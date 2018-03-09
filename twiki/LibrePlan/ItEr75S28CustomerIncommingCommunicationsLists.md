<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr75S28CustomerIncommingCommunicationsLists](ItEr75S28CustomerIncommingCommunicationsLists "Topic revision: 8 (20 Aug 2012 - 09:52:54)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr75S28CustomerIncommingCommunicationsLists?t=1520599866 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr75S28CustomerIncommingCommunicationsLists "Attach an image or document to this topic")  

<span id="ItEr75S28CustomerIncommingCommun"></span> [ItEr75S28CustomerIncommingCommunicationsLists](ItEr75S28CustomerIncommingCommunicationsLists)
==================================================================================================================================================

<span id="edittable1"></span>

|                        |                                                                                                |
|------------------------|------------------------------------------------------------------------------------------------|
| Story summary          | Customer incomming communication lists                                                         |
| Iteration              | [ItEr75week25To52](ItEr75week25To52)                                                           |
| FEA                    | [ItEr75S28CustomerIncommingCommunicationsLists](ItEr75S28CustomerIncommingCommunicationsLists) |
| Story Lead             |                                                                                                |
| Next Story             |                                                                                                |
| Passed acceptance test | No                                                                                             |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Add the external code when a whole order is imported as subcontrated task:

    order.setExternalCode(order.getCode)

although this operation is not permit by interfaz this one give us clarity on the code. All subcontrated task have filled the external code.

Also it is added the relationship from order entity (one-to-many) with its customer comunications in order to delete all the comunications if the associated order is removed.

-- [SusanaMontes](/twiki/bin/view/Main/SusanaMontes) - 03 Nov 2011

|     |     |
|-----|-----|
|     |     |

**Delay Causes**

Update the commits to libreplan.

**Final or Pending Considerations**

|     |     |
|-----|-----|
|     |     |

### <span id="Commits"></span> Commits

%RPSHOWGITCOMMITS%

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                           | [Start Date](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Task                                                                                                             | 7                                                                                                              | 10                                                                                                               | 0                                                                                                                | Low                                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                     | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                                    | [Create a list of incoming projects accepted by customers and contracted with the company](AnA15S01CustomerIncommingCommunicationsLists#TasK1) |                                                                                                                       |                                                                                                                         |                                                                                                                      |
| Task                                                                                                             | 7                                                                                                              | 8                                                                                                                | 0                                                                                                                | Low                                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                     | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                                    | [Mark the items of incoming projects communications as reviewed](AnA15S01CustomerIncommingCommunicationsLists#TasK2)                           |                                                                                                                       |                                                                                                                         |                                                                                                                      |
| Task                                                                                                             | 12                                                                                                             | 11                                                                                                               | 0                                                                                                                | Low                                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                     | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                                    | [Include filter in the incoming projects communications list](AnA15S01CustomerIncommingCommunicationsLists#TasK3)                              |                                                                                                                       |                                                                                                                         |                                                                                                                      |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr75S28CustomerIncommingCommunicationsLists?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                                               | 29                                                                                                                            | 0                                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                              |
| Total                                                                                                           | 29                                                                                                                            | 0                                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                              |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
