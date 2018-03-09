<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA03S02PerformanceOrderEdition](AnA03S02PerformanceOrderEdition "Topic revision: 7 (08 Nov 2010 - 17:39:09)") (08 Nov 2010, [JavierMoran](/twiki/bin/view/Main/JavierMoran))[Edit](AnA03S02PerformanceOrderEdition?t=1520599770 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA03S02PerformanceOrderEdition "Attach an image or document to this topic")  

<span id="AnA03S02PerformanceOrderEdition"></span> [AnA03S02PerformanceOrderEdition](AnA03S02PerformanceOrderEdition)
=====================================================================================================================

<span id="edittable1"></span>

|                        |                                                                    |
|------------------------|--------------------------------------------------------------------|
| Story summary          | Performance tuning in order edition window                         |
| Iteration              | [AnA03PerformanceTuning](AnA03PerformanceTuning)                   |
| FEA                    | [AnA03S02PerformanceOrderEdition](AnA03S02PerformanceOrderEdition) |
| Story Lead             |                                                                    |
| Next Story             |                                                                    |
| Passed acceptance test | No                                                                 |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Change_validation_of_unique_orde"></span> Change validation of unique order code and hours group from entity to XXXModel

The validation of being unique the order code has to be changed from being validated in the entities to be validated in the XXXModel becuase the validation is runned for each order element. It is needed just to execute it once for all the order elements of an order.

The same has to be done for the codes of the hours group. It has to be moved the validation from entities to XXXModel.

![warning](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif) It is important to realize that it will be needed to change the import system in order to do these validations too.

<span id="TasK2"></span>

#### <span id="Solve_the_reload_on_saving_order"></span> Solve the reload on saving order

When an order is saved it is reloaded completely. This causes an unnecessary delay because in this case this could be avoided.

This can be avoided. The only field that changes is the code. So we have three options to assess:

-   Really not load the generated code and in this case, not update the order completely.
-   Assess if update quickly only this column without reloading is an option.
-   Generate the code in the moment of adding the line to the order.

Of course, we have to see if technically the objects in the model have the ids and the codes generated although we do not reload the tree.

<span id="TasK3"></span>

#### <span id="Rendering_of_large_orders_with_t"></span> Rendering of large orders with the tree widget.

Now it is being used a paginated tree for editing an order with a page size of 50 elements per size. With this size, the change of page is really slow. So, we need to improve the times to browse and use the tree.

Steps to do are (not needed in this order):

-   Measure the time is being consumed in the interface for the rendering of these trees with this number of elements.
-   Do tests to identify inside a row the elements which takes longer to render. Assess if we can change some of the widgets of a row and delete and simplify these rows.
-   Assess solutions as load-on-demand. Can it be applied?
    -   <http://www.zkoss.org/smalltalks/loadondemand/>
    -   <http://www.zkoss.org/smalltalks/zkTreeModel/>
    -   <http://www.pichelhofer.at/ZKTests/BindJDBC11c.zul>
    -   <http://www.zkoss.org/forum/listComment/13844>
    -   <http://www.zkoss.org/forum/listComment/5567>
-   Checkout the ZK5 branch and make a merge to have it updated with the last changes in the repo. Assess if with the ZK5 version of the framework we have a better performance.
-   As a last solution we could reduce the size of the page - to 20 elements -. It would be nice to be able to show some feedback while changing the page it is being visited.

### <span id="User_stories"></span> User stories

-   [ItEr61S07PerformanceOrderEdition](ItEr61S07PerformanceOrderEdition)
-   [ItEr62S08PerformanceOrderEdition](ItEr62S08PerformanceOrderEdition)
-   [ItEr63S05PerformanceOrderEdition](ItEr63S05PerformanceOrderEdition)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA03S02PerformanceOrderEdition?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA03S02PerformanceOrderEdition?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA03S02PerformanceOrderEdition?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA03S02PerformanceOrderEdition?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA03S02PerformanceOrderEdition?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA03S02PerformanceOrderEdition?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA03S02PerformanceOrderEdition?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA03S02PerformanceOrderEdition?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                  | [Start Date](AnA03S02PerformanceOrderEdition?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA03S02PerformanceOrderEdition?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA03S02PerformanceOrderEdition?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| Task                                                                                               | 10                                                                                               | 10                                                                                                 | 0                                                                                                  | Low                                                                                               | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                       | [DiegoPino](/twiki/bin/view/Main/DiegoPino)                                                            | [Change validation of unique order code and hours group from entity to XXXModel](AnA03S02PerformanceOrderEdition#TasK1) |                                                                                                         |                                                                                                           |                                                                                                        |
| Task                                                                                               | 7                                                                                                | 0                                                                                                  | 7                                                                                                  | Low                                                                                               | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                       | [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde)                                                  | [Rendering of large orders with the tree widget.](AnA03S02PerformanceOrderEdition#TasK2)                                |                                                                                                         |                                                                                                           |                                                                                                        |
| Task                                                                                               | 20                                                                                               | 0                                                                                                  | 20                                                                                                 | Low                                                                                               | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                       | [JacoboAragunde](/twiki/bin/view/Main/JacoboAragunde)                                                  | [Rendering of large orders with the tree widget.](AnA03S02PerformanceOrderEdition#TasK3)                                |                                                                                                         |                                                                                                           |                                                                                                        |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
