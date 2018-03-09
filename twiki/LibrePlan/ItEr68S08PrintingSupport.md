<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr68S08PrintingSupport](ItEr68S08PrintingSupport "Topic revision: 5 (24 Jan 2011 - 16:24:05)") (24 Jan 2011, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr68S08PrintingSupport?t=1520599836 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr68S08PrintingSupport "Attach an image or document to this topic")  

<span id="ItEr68S08PrintingSupport"></span> [ItEr68S08PrintingSupport](ItEr68S08PrintingSupport)
================================================================================================

<span id="edittable1"></span>

|                        |                                                      |
|------------------------|------------------------------------------------------|
| Story summary          | Printing support                                     |
| Iteration              | [ItEr68week02To03](ItEr68week02To03)                 |
| FEA                    | [ItEr68S08PrintingSupport](ItEr68S08PrintingSupport) |
| Story Lead             |                                                      |
| Next Story             |                                                      |
| Passed acceptance test | No                                                   |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

Tested wkhtmltopdf tool but it's not working properly when adding a delay (`--javascript-delay 10000`). I'm not able to get a Gantt printed from command line.

Also compiled and tested Xan's script, but it's not working right now (even for simple pages, I'm not talking about a Gantt). It seems like an infinite loop or something like that.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 20 Jan 2011

Xan's script finally seems to work (not for igalia.com but yes for other webpages). In order to try it you need to compile with the following command.

    gcc -o photo photo.c `pkg-config --cflags --libs webkit-1.0`

The script lacks 2 features:

-   Delay parameter in order to wait some time before take the photo.
-   CSS parameter to pass a stylesheet that could modify the final result.

Doing more tests and trying to find out some JavaScript problems.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 24 Jan 2011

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

| [Tasks](ItEr68S08PrintingSupport?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr68S08PrintingSupport?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr68S08PrintingSupport?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr68S08PrintingSupport?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr68S08PrintingSupport?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr68S08PrintingSupport?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr68S08PrintingSupport?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr68S08PrintingSupport?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr68S08PrintingSupport?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr68S08PrintingSupport?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr68S08PrintingSupport?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Task                                                                                        | 20                                                                                        | 12.75                                                                                       | 0                                                                                           | Low                                                                                        | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                   | [Improve printing support](AnA07S03PrintingSupport#TasK1)                                       |                                                                                                  |                                                                                                    |                                                                                                 |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr68S08PrintingSupport?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr68S08PrintingSupport?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr68S08PrintingSupport?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr68S08PrintingSupport?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                              | 12.75                                                                                                    | 0                                                                                                        | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                         |
| Total                                                                                      | 12.75                                                                                                    | 0                                                                                                        | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                         |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
