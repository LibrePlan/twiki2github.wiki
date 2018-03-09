<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA18S02ConnectionConfiguration](AnA18S02ConnectionConfiguration "Topic revision: 2 (26 Apr 2012 - 20:23:03)") (26 Apr 2012, [JavierToja](/twiki/bin/view/Main/JavierToja))[Edit](AnA18S02ConnectionConfiguration?t=1520599804 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA18S02ConnectionConfiguration "Attach an image or document to this topic")  

<span id="AnA18S02ConnectionConfiguration"></span> [AnA18S02ConnectionConfiguration](AnA18S02ConnectionConfiguration)
=====================================================================================================================

<span id="edittable1"></span>

|                        |                                                                    |
|------------------------|--------------------------------------------------------------------|
| Story summary          | Connection configuration                                           |
| Iteration              | [AnA18MantisIntegration](AnA18MantisIntegration)                   |
| FEA                    | [AnA18S02ConnectionConfiguration](AnA18S02ConnectionConfiguration) |
| Story Lead             |                                                                    |
| Next Story             |                                                                    |
| Passed acceptance test | No                                                                 |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Configuration_data_fields_to_act"></span> Configuration data fields to activate and store the connection parameters with Mantis

This task consists of allowing the administrator to configure in the interface if LibrePlan is going to use Mantis and if so, the parameters to connect and interoperate with it.

The information will be stored in a new Hibernate component in the entity `Configuration`. The parameters will be:

-   mantisIntegrationEnabled
-   url
-   user
-   password

The interface to mange this values will be the following. It will be added a new tab in the page that is accessed clicking on: Administration/Management -&gt; LibrePlan Configuration.

There will be two areas:

-   Activation. It will have inside the field: Enable Mantis Integration
-   Parameters.
    -   URL
    -   User
    -   Password

### <span id="User_stories"></span> User stories

-   [ItEr76S20ConnectionConfiguration](ItEr76S20ConnectionConfiguration)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA18S02ConnectionConfiguration?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA18S02ConnectionConfiguration?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA18S02ConnectionConfiguration?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA18S02ConnectionConfiguration?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA18S02ConnectionConfiguration?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA18S02ConnectionConfiguration?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA18S02ConnectionConfiguration?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA18S02ConnectionConfiguration?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                         | [Start Date](AnA18S02ConnectionConfiguration?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA18S02ConnectionConfiguration?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA18S02ConnectionConfiguration?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| Task                                                                                               | 16                                                                                               | 20                                                                                                 | 0                                                                                                  | Low                                                                                               | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                       | [JavierToja](/twiki/bin/view/Main/JavierToja)                                                          | [Configuration data fields to activate and store the connection parameters with Mantis](AnA18S02ConnectionConfiguration#TasK1) |                                                                                                         | 22/04/2012                                                                                                | 22/04/2012                                                                                             |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA18S02ConnectionConfiguration?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](AnA18S02ConnectionConfiguration?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA18S02ConnectionConfiguration?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA18S02ConnectionConfiguration?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [JavierToja](/twiki/bin/view/Main/JavierToja)                                                     | 20                                                                                                              | 0                                                                                                               | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                |
| Total                                                                                             | 20                                                                                                              | 0                                                                                                               | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
