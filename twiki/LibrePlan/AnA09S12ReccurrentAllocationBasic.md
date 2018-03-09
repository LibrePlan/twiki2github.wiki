<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA09S12ReccurrentAllocationBasic](AnA09S12ReccurrentAllocationBasic "Topic revision: 3 (12 Jul 2013 - 15:40:06)") (12 Jul 2013, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](AnA09S12ReccurrentAllocationBasic?t=1520599789 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA09S12ReccurrentAllocationBasic "Attach an image or document to this topic")  

<span id="AnA09S12ReccurrentAllocationBasi"></span> [AnA09S12ReccurrentAllocationBasic](AnA09S12ReccurrentAllocationBasic)
==========================================================================================================================

<span id="edittable1"></span>

|                        |                                                                        |
|------------------------|------------------------------------------------------------------------|
| Story summary          | Recurrent Allocation Basic                                             |
| Iteration              | [AnA07PlanningWindow](AnA07PlanningWindow)                             |
| FEA                    | [AnA09S12ReccurrentAllocationBasic](AnA09S12ReccurrentAllocationBasic) |
| Story Lead             |                                                                        |
| Next Story             |                                                                        |
| Passed acceptance test | No                                                                     |

### <span id="Tasks"></span> Tasks

In this analysis it is gathered a first basic model for recurrent allocations.

<span id="TasK1"></span>

#### <span id="Data_model_to_store_the_recurren"></span> Data model to store the recurrent information

The data model that will be gathered for the scroll has the following fields:

-   Number of repetitions. It is the number of times that the recurrent allocation will be done.
-   Periodicity. It is the period that will be used to repeat the allocation done. This will be an enumerated type and will have three values:
    -   Daily
    -   Weekly
    -   Monthly

<span id="TasK2"></span>

#### <span id="Save_basic_data_for_recurrent_al"></span> Save basic data for recurrent allocation

In this task the purpose is to save the allocations (recurrent) in a basic way for the data coming from the interface. The strategy will be to generate the allocations in the business model, where it seems more feasible to introduce the change reusing the code and structures currently present In LibrePlan

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA09S12ReccurrentAllocationBasic?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA09S12ReccurrentAllocationBasic?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA09S12ReccurrentAllocationBasic?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA09S12ReccurrentAllocationBasic?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA09S12ReccurrentAllocationBasic?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA09S12ReccurrentAllocationBasic?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA09S12ReccurrentAllocationBasic?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA09S12ReccurrentAllocationBasic?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](AnA09S12ReccurrentAllocationBasic?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA09S12ReccurrentAllocationBasic?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA09S12ReccurrentAllocationBasic?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Task                                                                                                 | 0                                                                                                  | 0                                                                                                    | 0                                                                                                    | Low                                                                                                 |                                                                                                         |                                                                                                          | Implementation                                                                                           |                                                                                                           |                                                                                                             |                                                                                                          |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
