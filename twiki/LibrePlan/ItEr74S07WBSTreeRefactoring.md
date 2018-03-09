<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr74S07WBSTreeRefactoring](ItEr74S07WBSTreeRefactoring "Topic revision: 9 (19 Jun 2011 - 14:58:29)") (19 Jun 2011, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr74S07WBSTreeRefactoring?t=1520599853 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr74S07WBSTreeRefactoring "Attach an image or document to this topic")  

<span id="ItEr74S07WBSTreeRefactoring"></span> [ItEr74S07WBSTreeRefactoring](ItEr74S07WBSTreeRefactoring)
=========================================================================================================

<span id="edittable1"></span>

|                        |                                                            |
|------------------------|------------------------------------------------------------|
| Story summary          | WBS tree refactoring                                       |
| Iteration              | [ItEr74week14To24](ItEr74week14To24)                       |
| FEA                    | [ItEr74S07WBSTreeRefactoring](ItEr74S07WBSTreeRefactoring) |
| Story Lead             |                                                            |
| Next Story             |                                                            |
| Passed acceptance test | No                                                         |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Created a new test class called `OrderElementTreeModelTest` with tests for basic operations:

-   Add element
-   Remove element
-   Add advances on element
-   Add criteria on element

`OrderElementTreeModel` extends `EntitiesTree` (in the webapp module), and defines a method `added` which is called after some element is added to the tree. The implementation for this method calls to `updateCriterionRequirementsInHierarchy` method which finally calls to `OrderElement::updateCriterionRequirements` (in business).

Which means that `OrderElementTreeModel` is taking care of some business logic and it shouldn't. So, method `EntitiesTree::added` is removed. We need to still keep calling to `OrderElement::updateCriterionRequirements` at some point, but in the business module (that should be in charge of this logic).

In the business part there're an interface called `ITreeParentNode` implemented by `TreeNodeOnList` (with all the basic behaviour for operations) and defining some abstract methods `onChildAdded` and `onChildRevomed`. `TreeNodeOnList` is extended by `TreeNodeOnListWithSchedulingState` (in charge of keep scheduling state with proper values) which defines a method `onChildRevomedAditionalActions`. This method is overridden at `ChildrenManipulator` class inside `OrderLineGroup`.

Then I added a new `onChildAddedAditionalActions` in `TreeNodeOnListWithSchedulingState` to take care of update criteria.

All the business logic related with entities used in `OrderElement` (like criteria, advances, ...) when some element is added or removed should be controlled by these 2 methods in `ChildrenManipulator`:

-   `onChildAddedAditionalActions`
-   `onChildRemovedAditionalActions`

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 19 Apr 2011

We will need to do some refactorization to use the same methods in all the cases. Moreover, templates part is broken as it has a particular implementation that should be reused when possible.

For the moment I've been adding more and more tests to `OrderElementTreeModelTest` and patching current implementation to make it works.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 04 May 2011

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

| [Tasks](ItEr74S07WBSTreeRefactoring?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr74S07WBSTreeRefactoring?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr74S07WBSTreeRefactoring?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr74S07WBSTreeRefactoring?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr74S07WBSTreeRefactoring?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr74S07WBSTreeRefactoring?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr74S07WBSTreeRefactoring?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr74S07WBSTreeRefactoring?sortcol=7;table=2;up=0#sorted_table "Sort by this column")   | [Start Date](ItEr74S07WBSTreeRefactoring?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr74S07WBSTreeRefactoring?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr74S07WBSTreeRefactoring?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Task                                                                                           | 20                                                                                           | 42.75                                                                                          | 0                                                                                              | Low                                                                                           | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                   | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                      | [Do the tests and implement things in order to satisfy operations](AnA08S12WBSTreeRefactoring#TasK1) |                                                                                                     |                                                                                                       |                                                                                                    |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr74S07WBSTreeRefactoring?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr74S07WBSTreeRefactoring?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr74S07WBSTreeRefactoring?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr74S07WBSTreeRefactoring?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                 | 42.75                                                                                                       | 0                                                                                                           | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                            |
| Total                                                                                         | 42.75                                                                                                       | 0                                                                                                           | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                            |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
