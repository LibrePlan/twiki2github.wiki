<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA17S01ConfigurationUnitInterfaceCorrections](AnA17S01ConfigurationUnitInterfaceCorrections "Topic revision: 3 (03 Jan 2012 - 18:17:30)") (03 Jan 2012, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](AnA17S01ConfigurationUnitInterfaceCorrections?t=1520599802 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA17S01ConfigurationUnitInterfaceCorrections "Attach an image or document to this topic")  

<span id="AnA17S01ConfigurationUnitInterfa"></span> [AnA17S01ConfigurationUnitInterfaceCorrections](AnA17S01ConfigurationUnitInterfaceCorrections)
==================================================================================================================================================

<span id="edittable1"></span>

|                        |                                                                                                |
|------------------------|------------------------------------------------------------------------------------------------|
| Story summary          | Configuration unit interface corrections                                                       |
| Iteration              | [AnA17MachineDerivatedAllocation](AnA17MachineDerivatedAllocation)                             |
| FEA                    | [AnA17S01ConfigurationUnitInterfaceCorrections](AnA17S01ConfigurationUnitInterfaceCorrections) |
| Story Lead             |                                                                                                |
| Next Story             |                                                                                                |
| Passed acceptance test | No                                                                                             |

### <span id="Tasks"></span> Tasks

This analysis story contains several interface corrections needed in the configuration unit module for machines

<span id="TasK1"></span>

#### <span id="Input_box_for_alpha"></span> Input box for alpha

Input box for the alpha value of the configuration units must take values &gt;0 (we can get a minimun of 0.1). So, negative values and letters must no be allowed.

It must be prevented to save giving an appropiate pop-up message in red informing about the incorrect values.

Now it is saved and the previous value it is kept. Avoid abandoning the window in this happens.

<span id="TasK2"></span>

#### <span id="Avoid_having_two_configuration_u"></span> Avoid having two configuration units with the same name in the same machine

Now it is possible to save to configuration units with the same name. Introduce a validation to avoid this.

<span id="TasK3"></span>

#### <span id="Sort_the_workers_by_lastname_nam"></span> Sort the workers by lastname, name in the resource selection combo in a configuration unit

Now the order in which the workers appear to assign one of them to a configuration unit shows them in a random order or by creation date. Sort this in order to make it easy to locate a worker to be chosen.

<span id="TasK4"></span>

#### <span id="Start_date_fo_worker_assigment_t"></span> Start date fo worker assigment to a configuration unit is mandatory

Now the start date of the worker assigment to a configuration unit is mandatory so far. However, you can delete it, and save the machine withouth being notified with an error message.

So, implemente this validation in a pop-up and avoid to save a machine with this condition.

<span id="TasK5"></span>

#### <span id="Sort_the_configuration_unit_by_n"></span> Sort the configuration unit by name

Now the order of the configuration units is random. This is a problem. So, show them sorted by name.

<span id="TasK6"></span>

#### <span id="Incorrect_behavior_of_the_criter"></span> Incorrect behavior of the criterion selection combo

Now in the combo to select a criterion to be used in a configuration unit, in the component that it is being used are not showed all the criteria.

This is an error. Use in the case the criteria selection combo that is being used, for instance, in the criteria satisfaction assignment for a resource.

### <span id="User_stories"></span> User stories

-   [ItEr76S07ConfigurationUnitInterfaceCorrections](ItEr76S07ConfigurationUnitInterfaceCorrections)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                              | [Start Date](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Task                                                                                                             | 2                                                                                                              | 0                                                                                                                | 2                                                                                                                | Low                                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                     |                                                                                                                      | [Input box for alpha](AnA17S01ConfigurationUnitInterfaceCorrections#TasK1)                                                                        |                                                                                                                       |                                                                                                                         |                                                                                                                      |
| Task                                                                                                             | 2                                                                                                              | 0                                                                                                                | 2                                                                                                                | Low                                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                     |                                                                                                                      | [Avoid having two configuration units with the same name in the same machine](AnA17S01ConfigurationUnitInterfaceCorrections#TasK2)                |                                                                                                                       |                                                                                                                         |                                                                                                                      |
| Task                                                                                                             | 2                                                                                                              | 0                                                                                                                | 2                                                                                                                | Low                                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                     |                                                                                                                      | [Sort the workers by lastname, name in the resource selection combo in a configuration unit](AnA17S01ConfigurationUnitInterfaceCorrections#TasK3) |                                                                                                                       |                                                                                                                         |                                                                                                                      |
| Task                                                                                                             | 2                                                                                                              | 0                                                                                                                | 2                                                                                                                | Low                                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                     |                                                                                                                      | [Start date fo worker assigment to a configuration unit is mandatory](AnA17S01ConfigurationUnitInterfaceCorrections#TasK4)                        |                                                                                                                       |                                                                                                                         |                                                                                                                      |
| Task                                                                                                             | 2                                                                                                              | 0                                                                                                                | 2                                                                                                                | Low                                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                     |                                                                                                                      | [Sort the configuration unit by name](AnA17S01ConfigurationUnitInterfaceCorrections#TasK5)                                                        |                                                                                                                       |                                                                                                                         |                                                                                                                      |
| Task                                                                                                             | 3                                                                                                              | 0                                                                                                                | 3                                                                                                                | Low                                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                                     |                                                                                                                      | [Incorrect behavior of the criterion selection combo](AnA17S01ConfigurationUnitInterfaceCorrections#TasK6)                                        |                                                                                                                       |                                                                                                                         |                                                                                                                      |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](AnA17S01ConfigurationUnitInterfaceCorrections?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
|                                                                                                                 | 0                                                                                                                             | 0                                                                                                                             | ![DONE](/twiki/pub/TWiki/TWikiDocGraphics/choice-yes.gif "DONE")                                               |
| Total                                                                                                           | 0                                                                                                                             | 0                                                                                                                             | ![DONE](/twiki/pub/TWiki/TWikiDocGraphics/choice-yes.gif "DONE")                                               |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
