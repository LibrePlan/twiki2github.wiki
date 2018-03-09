<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr77S14BoundUsersWebServices](ItEr77S14BoundUsersWebServices "Topic revision: 4 (28 Nov 2012 - 17:12:59)") (28 Nov 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr77S14BoundUsersWebServices?t=1520599884 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr77S14BoundUsersWebServices "Attach an image or document to this topic")  

<span id="ItEr77S14BoundUsersWebServices"></span> [ItEr77S14BoundUsersWebServices](ItEr77S14BoundUsersWebServices)
==================================================================================================================

<span id="edittable1"></span>

|                        |                                                                  |
|------------------------|------------------------------------------------------------------|
| Story summary          | Bound Users Web Services                                         |
| Iteration              | [ItEr77Week34To44](ItEr77Week34To44)                             |
| FEA                    | [ItEr77S14BoundUsersWebServices](ItEr77S14BoundUsersWebServices) |
| Story Lead             |                                                                  |
| Next Story             |                                                                  |
| Passed acceptance test | No                                                               |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

The new services are implemented under a new URL `/ws/rest/bounduser/` that is restricted by Spring Security to `ROLE_BOUND_USER`.

The URLs of the new services are:

-   Service to get tasks assigned to a bound user: `/bounduser/mytasks`
-   Service to get personal timesheets data of a task: `/bounduser/timesheets/{task-code}/`
-   Service to import data for personal timesheets: `/bounduser/timesheets/`

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 08 Nov 2012

Added documentation about the new web services.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 28 Nov 2012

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

| [Tasks](ItEr77S14BoundUsersWebServices?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr77S14BoundUsersWebServices?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr77S14BoundUsersWebServices?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr77S14BoundUsersWebServices?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr77S14BoundUsersWebServices?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr77S14BoundUsersWebServices?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr77S14BoundUsersWebServices?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr77S14BoundUsersWebServices?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr77S14BoundUsersWebServices?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr77S14BoundUsersWebServices?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr77S14BoundUsersWebServices?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| Task                                                                                              | 1                                                                                               | 1                                                                                                 | 0                                                                                                 | Low                                                                                              | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                        | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                         | [Service to get tasks assigned to a bound user](AnA1204BoundUsersWebServices#TasK1)                   |                                                                                                        |                                                                                                          |                                                                                                       |
| Task                                                                                              | 1                                                                                               | 1                                                                                                 | 0                                                                                                 | Low                                                                                              | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                        | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                         | [Service to get personal timesheets data of a task](AnA1204BoundUsersWebServices#TasK2)               |                                                                                                        |                                                                                                          |                                                                                                       |
| Task                                                                                              | 1                                                                                               | 2.5                                                                                               | 0                                                                                                 | Low                                                                                              | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                        | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                         | [Service to import data for personal timesheets](AnA1204BoundUsersWebServices#TasK3)                  |                                                                                                        |                                                                                                          |                                                                                                       |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
