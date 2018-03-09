<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA04S04NavalPlanVersion](AnA04S04NavalPlanVersion "Topic revision: 3 (20 Aug 2012 - 09:52:44)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](AnA04S04NavalPlanVersion?t=1520599772 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA04S04NavalPlanVersion "Attach an image or document to this topic")  

<span id="AnA04S04NavalPlanVersion"></span> [AnA04S04NavalPlanVersion](AnA04S04NavalPlanVersion)
================================================================================================

<span id="edittable1"></span>

|                        |                                                      |
|------------------------|------------------------------------------------------|
| Story summary          | LibrePlan version                                    |
| Iteration              | [AnA04Architecture](AnA04Architecture)               |
| FEA                    | [AnA04S04NavalPlanVersion](AnA04S04NavalPlanVersion) |
| Story Lead             |                                                      |
| Next Story             |                                                      |
| Passed acceptance test | No                                                   |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Add_version_to_LibrePlan_interfa"></span> Add version to LibrePlan interface

This task is to show the LibrePlan version in the interface of the program.

The idea is to define the project version of the project and display in in the web interface.

To configure the version of LibrePlan the following steps have to be done:

1.  It is going to be used the parent pom.xml tag to get the version information. The first version it is needed to register is **0.9.0**. Change this.
2.  Change the pom.xml files in the subprojects to take the same version as the parent pom.xml version. Look to this link to get the parent pom version for use in the same way in the pom.xml of the subprojects. <http://docs.codehaus.org/display/MAVENUSER/MavenPropertiesGuide>
3.  Create a bean with Singleton scope called *VersionInformation* for a class with just a property called *versionName*. Configure the initialization of this variable of type String to ${project.version}. This will be filtered and substituted by the value configure, in our case, **0.9.0**.
4.  Include this version in the login page of the application, The location will be in the line of the browsers supported righ aligned.

### <span id="User_stories"></span> User stories

-   [ItEr64S08NavalPlanVersion](ItEr64S08NavalPlanVersion)
-   [ItEr65S03NavalPlanVersionItEr64S08](ItEr65S03NavalPlanVersionItEr64S08)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA04S04NavalPlanVersion?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA04S04NavalPlanVersion?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA04S04NavalPlanVersion?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA04S04NavalPlanVersion?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA04S04NavalPlanVersion?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA04S04NavalPlanVersion?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA04S04NavalPlanVersion?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA04S04NavalPlanVersion?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](AnA04S04NavalPlanVersion?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA04S04NavalPlanVersion?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA04S04NavalPlanVersion?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Task                                                                                        | 0                                                                                         | 0                                                                                           | 0                                                                                           | Low                                                                                        | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                | [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                               | [Add version to LibrePlan interface](AnA04S04NavalPlanVersion#TasK1)                            |                                                                                                  |                                                                                                    |                                                                                                 |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA04S04NavalPlanVersion?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](AnA04S04NavalPlanVersion?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA04S04NavalPlanVersion?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA04S04NavalPlanVersion?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| [SusanaMontes](/twiki/bin/view/Main/SusanaMontes)                                          | 0                                                                                                        | 0                                                                                                        | ![DONE](/twiki/pub/TWiki/TWikiDocGraphics/choice-yes.gif "DONE")                          |
| Total                                                                                      | 0                                                                                                        | 0                                                                                                        | ![DONE](/twiki/pub/TWiki/TWikiDocGraphics/choice-yes.gif "DONE")                          |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
