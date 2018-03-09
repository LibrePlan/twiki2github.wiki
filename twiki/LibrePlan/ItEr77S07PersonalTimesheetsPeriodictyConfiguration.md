<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr77S07PersonalTimesheetsPeriodictyConfiguration](ItEr77S07PersonalTimesheetsPeriodictyConfiguration "Topic revision: 6 (11 Sep 2012 - 06:13:37)") (11 Sep 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?t=1520599882 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr77S07PersonalTimesheetsPeriodictyConfiguration "Attach an image or document to this topic")  

<span id="ItEr77S07PersonalTimesheetsPerio"></span> [ItEr77S07PersonalTimesheetsPeriodictyConfiguration](ItEr77S07PersonalTimesheetsPeriodictyConfiguration)
============================================================================================================================================================

<span id="edittable1"></span>

|                        |                                                                                                          |
|------------------------|----------------------------------------------------------------------------------------------------------|
| Story summary          | Personal Timesheets Periodicty Configuration                                                             |
| Iteration              | [ItEr77Week34To44](ItEr77Week34To44)                                                                     |
| FEA                    | [ItEr77S07PersonalTimesheetsPeriodictyConfiguration](ItEr77S07PersonalTimesheetsPeriodictyConfiguration) |
| Story Lead             |                                                                                                          |
| Next Story             |                                                                                                          |
| Passed acceptance test | No                                                                                                       |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Created a remote branch called `personal-timesheets-periodicity` to work in these tasks.

#### <span id="Rename_monthly_timesheets_to_per"></span> Rename monthly timesheets to personal timesheets

From now on in the UI the users will see **personal timesheet** instead of *monthly timesheet* as they could change the periodicity.

Liquibase change for the work report type has been added too.

No refactorings in the source code names have been done so far.

#### <span id="Add_new_option_to_configure_time"></span> Add new option to configure timesheet periodicity

Add new attribute in `Configuration` class, using a enum to store the different periodicity options.

Add option in configuration window.

Disable option if there's any personal timehseet already stored in the DB.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 27 Aug 2012

#### <span id="Modify_list_of_personal_timeshee"></span> Modify list of personal timesheets in user dashboard

The list of personal timesheets in the user dashboard has been changed to take into account the periodicity.

The format to represent a personal timesheet depending on the periodicity is:

-   Monthly: July 2012, August 2012, ..., January 2013, ...
-   Twice monthly: July 2012 1st fortnight, July 2012 2nd fortnight, August 2012 1st fortnight, ..., January 2013 1st fortnight, ...
-   Weekly: Week 30 (July 2012), Week 31 (July - August 2012), ..., Week 1 (December 2012 - January 2013), ...

Most of the methods that need to be changed delegates its behavior in the new enum `PersonalTimesheetsPeriodicityEnum`, which is in charge to calculate the start and end of a personal timesheet depending on the periodicity and so on.

#### <span id="Change_UI_for_editing_a_personal"></span> Change UI for editing a personal timehseet depending on periodicity

The UI to edit a personal timesheet has been adapted to work correctly depending on the periodicity. Again trying to delegate as much as possible in `PersonalTimesheetsPeriodicityEnum`.

Also the option to create a personal timesheet from work reports window has been reviewed and adapted accordingly.

Moreover, the source code has been refactored in order to change *monthly timesheet* for *personal timesheet* in order to avoid misunderstandings in the future.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 28 Aug 2012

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

| [Tasks](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=7;table=2;up=0#sorted_table "Sort by this column")      | [Start Date](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr77S07PersonalTimesheetsPeriodictyConfiguration?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Task                                                                                                                  | 2                                                                                                                   | 0.5                                                                                                                   | 0                                                                                                                     | Low                                                                                                                  | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                                             | [Rename monthly timesheets to personal timesheets](AnA12S05PersonalTimesheetsPeriodictyConfiguration#TasK1)                    |                                                                                                                            |                                                                                                                              |                                                                                                                           |
| Task                                                                                                                  | 2                                                                                                                   | 2                                                                                                                     | 0                                                                                                                     | Low                                                                                                                  | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                                             | [Add new option to configure timesheet periodicity](AnA12S05PersonalTimesheetsPeriodictyConfiguration#TasK2)                   |                                                                                                                            |                                                                                                                              |                                                                                                                           |
| Task                                                                                                                  | 5                                                                                                                   | 2.5                                                                                                                   | 0                                                                                                                     | Low                                                                                                                  | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                                             | [Modify list of personal timesheets in user dashboard](AnA12S05PersonalTimesheetsPeriodictyConfiguration#TasK3)                |                                                                                                                            |                                                                                                                              |                                                                                                                           |
| Task                                                                                                                  | 7                                                                                                                   | 4                                                                                                                     | 0                                                                                                                     | Low                                                                                                                  | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                                             | [Change UI for editing a personal timehseet depending on periodicity](AnA12S05PersonalTimesheetsPeriodictyConfiguration#TasK4) |                                                                                                                            |                                                                                                                              |                                                                                                                           |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
