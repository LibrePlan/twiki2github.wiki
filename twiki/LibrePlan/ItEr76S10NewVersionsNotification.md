<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr76S10NewVersionsNotification](ItEr76S10NewVersionsNotification "Topic revision: 2 (20 Aug 2012 - 09:50:16)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr76S10NewVersionsNotification?t=1520599871 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr76S10NewVersionsNotification "Attach an image or document to this topic")  

<span id="ItEr76S10NewVersionsNotification"></span> [ItEr76S10NewVersionsNotification](ItEr76S10NewVersionsNotification)
========================================================================================================================

<span id="edittable1"></span>

|                        |                                                                      |
|------------------------|----------------------------------------------------------------------|
| Story summary          | System to notify users about new versions being published            |
| Iteration              | [ItEr76Week01To33](ItEr76Week01To33)                                 |
| FEA                    | [ItEr76S10NewVersionsNotification](ItEr76S10NewVersionsNotification) |
| Story Lead             |                                                                      |
| Next Story             |                                                                      |
| Passed acceptance test | No                                                                   |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

In order to implement this feature the class `VersionInformation` has been modified.

This class will be in charge to store the cached value if a new version is detected.

The method used to make the GET request is java.net.URL.openStream()

Patches were pushed to `libreplan-1.2` branch too, because of conversation in the forum with an user: <http://sourceforge.net/projects/libreplan/forums/forum/1085570/topic/4933213>

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 13 Jan 2012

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

| [Tasks](ItEr76S10NewVersionsNotification?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr76S10NewVersionsNotification?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr76S10NewVersionsNotification?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr76S10NewVersionsNotification?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr76S10NewVersionsNotification?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr76S10NewVersionsNotification?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr76S10NewVersionsNotification?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr76S10NewVersionsNotification?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr76S10NewVersionsNotification?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr76S10NewVersionsNotification?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr76S10NewVersionsNotification?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Task                                                                                                | 3                                                                                                 | 2                                                                                                   | 0                                                                                                   | Low                                                                                                | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                        | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                           | [Show notification to admins when a new version is released](AnA08S17NewVersionsNotification#TasK1)     |                                                                                                          |                                                                                                            |                                                                                                         |
| Task                                                                                                | 2                                                                                                 | 2                                                                                                   | 0                                                                                                   | Low                                                                                                | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                        | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                           | [Add option to disable notification](AnA08S17NewVersionsNotification#TasK2)                             |                                                                                                          |                                                                                                            |                                                                                                         |
| Task                                                                                                | 2                                                                                                 | 2                                                                                                   | 0                                                                                                   | Low                                                                                                | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                        | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                           | [Add option to request permissions to collect stats](AnA08S17NewVersionsNotification#TasK3)             |                                                                                                          |                                                                                                            |                                                                                                         |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
