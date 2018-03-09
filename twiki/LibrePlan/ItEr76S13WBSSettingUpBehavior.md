<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr76S13WBSSettingUpBehavior](ItEr76S13WBSSettingUpBehavior "Topic revision: 8 (20 Aug 2012 - 09:50:16)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr76S13WBSSettingUpBehavior?t=1520599872 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr76S13WBSSettingUpBehavior "Attach an image or document to this topic")  

<span id="ItEr76S13WBSSettingUpBehavior"></span> [ItEr76S13WBSSettingUpBehavior](ItEr76S13WBSSettingUpBehavior)
===============================================================================================================

<span id="edittable1"></span>

|                        |                                                                |
|------------------------|----------------------------------------------------------------|
| Story summary          | Improve WBS Configuration Behavior                             |
| Iteration              | [ItEr76Week01To33](ItEr76Week01To33)                           |
| FEA                    | [ItEr76S13WBSSettingUpBehavior](ItEr76S13WBSSettingUpBehavior) |
| Story Lead             |                                                                |
| Next Story             |                                                                |
| Passed acceptance test | No                                                             |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

#### <span id="Change_leaf_creation_behavior_wh"></span> [Change leaf creation behavior when selected parent is a leaf with zero hours](AnA08S18WBSSettingUpBehavior#TasK1)

To implement this new behavior 2 new methods were added to `org.libreplan.business.trees.ITreeNode`:

-   `isEmptyLeaf()`: To check if a leaf is or not empty (no hours, no criteria, no progresses...). This method is used in `org.libreplan.web.tree.EntitiesTree.turnIntoContainerIfNeeded(ITreeNode? )`, if true the leaf is not added to the new container created.
-   `isLeaf()`: To avoid using `org.libreplan.web.tree.TreeController.isLine(T)` (that has been removed). `isLine()` checked that the element has not children, but after adding the previous condition when you're creating the container and the leaf is empty, as you're not adding the leaf, the container has not children for a while, however it's a leaf (or line).

Moreover the method `org.libreplan.web.tree.EntitiesTree.addElementAt(T, String, int)` has been modified and now it returns the new element. This is used in `org.libreplan.web.tree.TreeController.addElement(Component)` to update the hours input in the new element and parents. As now if the leaf is empty the old element is removed you cannot use it to update the hours inputs.

Finally, `org.libreplan.business.orders.entities.OrderLine.toContainer()` was modified to keep the task name if the leaf is empty. Otherwise, *new container* is used for the moment.

#### <span id="Change_leaf_creation_behavior_wh"></span> [Change leaf creation behavior when selected a not empty leaf task](AnA08S18WBSSettingUpBehavior#TasK2)

The first part of this task (put an empty name) is already pushed. It just needed a change in the method `org.libreplan.business.orders.entities.OrderLine.toContainer()`. Then it was needed to fix some tests in `OrderElementTreeModelTest`.

To fix the issue with the focus, a new map has been added `org.libreplan.web.tree.TreeController.Renderer.nameTextboxByElement` in order to know the `Textbox` corresponding to the different tasks.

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

| [Tasks](ItEr76S13WBSSettingUpBehavior?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr76S13WBSSettingUpBehavior?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr76S13WBSSettingUpBehavior?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr76S13WBSSettingUpBehavior?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr76S13WBSSettingUpBehavior?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr76S13WBSSettingUpBehavior?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr76S13WBSSettingUpBehavior?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr76S13WBSSettingUpBehavior?sortcol=7;table=2;up=0#sorted_table "Sort by this column")               | [Start Date](ItEr76S13WBSSettingUpBehavior?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr76S13WBSSettingUpBehavior?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr76S13WBSSettingUpBehavior?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Task                                                                                             | 7                                                                                              | 6.75                                                                                             | 0                                                                                                | Low                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                     | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                        | [Change leaf creation behavior when selected parent is a leaf with zero hours](AnA08S18WBSSettingUpBehavior#TasK1) |                                                                                                       |                                                                                                         |                                                                                                      |
| Task                                                                                             | 3                                                                                              | 2                                                                                                | 0                                                                                                | Low                                                                                             | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                     | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                        | [Change leaf creation behavior when selected a not empty leaf task](AnA08S18WBSSettingUpBehavior#TasK2)            |                                                                                                       |                                                                                                         |                                                                                                      |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr76S13WBSSettingUpBehavior?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr76S13WBSSettingUpBehavior?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr76S13WBSSettingUpBehavior?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr76S13WBSSettingUpBehavior?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                   | 8.75                                                                                                          | 0                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                              |
| Total                                                                                           | 8.75                                                                                                          | 0                                                                                                             | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                              |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
