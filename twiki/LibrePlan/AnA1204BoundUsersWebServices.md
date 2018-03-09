<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA1204BoundUsersWebServices](AnA1204BoundUsersWebServices "Topic revision: 1 (08 Nov 2012 - 11:43:31)") (08 Nov 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](AnA1204BoundUsersWebServices?t=1520599792 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA1204BoundUsersWebServices "Attach an image or document to this topic")  

<span id="AnA1204BoundUsersWebServices"></span> [AnA1204BoundUsersWebServices](AnA1204BoundUsersWebServices)
============================================================================================================

<span id="edittable1"></span>

|                        |                                                              |
|------------------------|--------------------------------------------------------------|
| Story summary          | Bound Users Web Services                                     |
| Iteration              | [AnA12WebServices](AnA12WebServices)                         |
| FEA                    | [AnA1204BoundUsersWebServices](AnA1204BoundUsersWebServices) |
| Story Lead             |                                                              |
| Next Story             |                                                              |
| Passed acceptance test | No                                                           |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Service_to_get_tasks_assigned_to"></span> Service to get tasks assigned to a bound user

It should return the information in **My tasks** area in the user dashboard.

The service should be able to be called with the credentials of a bound user.

<span id="TasK2"></span>

#### <span id="Service_to_get_personal_timeshee"></span> Service to get personal timesheets data of a task

It'll return the list of days and hours reported on a given task in personal timesheets. The user should send as GET parameter the task code (`OrderElement` code) and the list will return the worked hours registered in the personal timesheets of that user for the task.

Again a bound user should be able to call this service.

<span id="TasK3"></span>

#### <span id="Service_to_import_data_for_perso"></span> Service to import data for personal timesheets

In this case it'll be implemented a `POST` service that will allow to a bound user report hours in some of his/her assigned tasks. The service will receive a XML with the data and it'll created/modify the personal timesheets information as required.

Again a bound user should be able to call this service.

### <span id="User_stories"></span> User stories

-   [ItEr77S14BoundUsersWebServices](ItEr77S14BoundUsersWebServices)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA1204BoundUsersWebServices?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA1204BoundUsersWebServices?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA1204BoundUsersWebServices?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA1204BoundUsersWebServices?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA1204BoundUsersWebServices?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA1204BoundUsersWebServices?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA1204BoundUsersWebServices?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA1204BoundUsersWebServices?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](AnA1204BoundUsersWebServices?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA1204BoundUsersWebServices?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA1204BoundUsersWebServices?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Task                                                                                            | 1                                                                                             | 1                                                                                               | 0                                                                                               | Low                                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                      | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                       | [Service to get tasks assigned to a bound user](AnA1204BoundUsersWebServices#TasK1)                 |                                                                                                      |                                                                                                        |                                                                                                     |
| Task                                                                                            | 1                                                                                             | 1                                                                                               | 0                                                                                               | Low                                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                      | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                       | [Service to get personal timesheets data of a task](AnA1204BoundUsersWebServices#TasK2)             |                                                                                                      |                                                                                                        |                                                                                                     |
| Task                                                                                            | 1                                                                                             | 1                                                                                               | 0                                                                                               | Low                                                                                            | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                      | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                       | [Service to import data for personal timesheets](AnA1204BoundUsersWebServices#TasK3)                |                                                                                                      |                                                                                                        |                                                                                                     |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
