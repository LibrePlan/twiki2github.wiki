<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr74S05PrintingSupportItEr73S05](ItEr74S05PrintingSupportItEr73S05 "Topic revision: 13 (20 Aug 2012 - 09:52:53)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr74S05PrintingSupportItEr73S05?t=1520599853 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr74S05PrintingSupportItEr73S05 "Attach an image or document to this topic")  

<span id="ItEr74S05PrintingSupportItEr73S0"></span> [ItEr74S05PrintingSupportItEr73S05](ItEr74S05PrintingSupportItEr73S05)
==========================================================================================================================

<span id="edittable1"></span>

|                        |                                                                        |
|------------------------|------------------------------------------------------------------------|
| Story summary          | Printing support                                                       |
| Iteration              | [ItEr74week14To24](ItEr74week14To24)                                   |
| FEA                    | [ItEr74S05PrintingSupportItEr73S05](ItEr74S05PrintingSupportItEr73S05) |
| Story Lead             |                                                                        |
| Next Story             |                                                                        |
| Passed acceptance test | No                                                                     |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

After cleaning the cache, when entering a project for first time usually some timeline related errors happen. For example one of these errors that can happen is: Timeline.Platform.browser undefined in graphics.js. This object is defined in platform.js.

How did this come to happen? timelineapi.js is the responsible of loading all the dependencies related with the chart. For this uses the technique described here: <http://yuiblog.com/blog/2008/07/22/non-blocking-scripts/> This typical technique for adding dependencies consists on adding new

    <script>

tags to head. This has the effect on most browsers of loading the scripts in parallel. Normally the scripts are loaded sequentially to avoid potential pitfalls. At least in Minefield 4.0b13pre the scripts are executed as soon as are received. In this case graphics.js happened to be received before platform.js causing the error.

Possible solutions: Merge timeline dependencies in one file. Include dependencies dinamically but wait for the depenencies to be loaded. Listening to some event produced when the load of the script is finished and then load the next one.

-- [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez) - 05 Apr 2011

Once the scripts are in the cache, it seems that this error is much harder to reproduce since the scripts are added in the correct order and are immediately available. In the case of printing, the cached files are not preserved among executions causing random errors due to race conditions.

-- [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez) - 05 Apr 2011

Finally all timeline dependencies are merged in one file, timeplot.js

-- [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez) - 10 Apr 2011

Now printing seems to work properly, anyway it would be great to avoid CutyCapt because of the X server needed.

The best solution would be gnome-web-photo, but it doesn't have a parameter to delay the photo. But reported and if we're lucky they would add it soon: <https://bugzilla.gnome.org/show_bug.cgi?id=647434>

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 11 Apr 2011

It seems that alternatives to CutyCapt also requires a X server, as I'm getting the following error trying to rum them in a server:

    Gtk-WARNING **: cannot open display:

So, for the moment we're going to go with **CutyCapt**.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 09 May 2011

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

| [Tasks](ItEr74S05PrintingSupportItEr73S05?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr74S05PrintingSupportItEr73S05?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr74S05PrintingSupportItEr73S05?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr74S05PrintingSupportItEr73S05?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr74S05PrintingSupportItEr73S05?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr74S05PrintingSupportItEr73S05?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr74S05PrintingSupportItEr73S05?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr74S05PrintingSupportItEr73S05?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr74S05PrintingSupportItEr73S05?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr74S05PrintingSupportItEr73S05?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr74S05PrintingSupportItEr73S05?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Task                                                                                                 | 20                                                                                                 | 29                                                                                                   | 0                                                                                                    | Low                                                                                                 | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                         | [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez)                                                      | [Improve printing support](AnA07S03PrintingSupport#TasK1)                                                | 21/03/2011                                                                                                | 03/04/2011                                                                                                  |                                                                                                          |
| Task                                                                                                 | 20                                                                                                 | 0                                                                                                    | 0                                                                                                    | Low                                                                                                 | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                         | [LorenzoTilve](/twiki/bin/view/Main/LorenzoTilve)                                                        | [Improve printing support](AnA07S03PrintingSupport#TasK1)                                                | 21/03/2011                                                                                                | 03/04/2011                                                                                                  |                                                                                                          |
| Task                                                                                                 | 8                                                                                                  | 8                                                                                                    | 0                                                                                                    | Low                                                                                                 | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                         | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                            | [Improve printing support](AnA07S03PrintingSupport#TasK1)                                                |                                                                                                           |                                                                                                             |                                                                                                          |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr74S05PrintingSupportItEr73S05?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr74S05PrintingSupportItEr73S05?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr74S05PrintingSupportItEr73S05?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr74S05PrintingSupportItEr73S05?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| [LorenzoTilve](/twiki/bin/view/Main/LorenzoTilve)                                                   | 0                                                                                                                 | 0                                                                                                                 | ![DONE](/twiki/pub/TWiki/TWikiDocGraphics/choice-yes.gif "DONE")                                   |
| [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                       | 8                                                                                                                 | 0                                                                                                                 | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                  |
| [OscarGonzalez](/twiki/bin/view/Main/OscarGonzalez)                                                 | 29                                                                                                                | 0                                                                                                                 | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                  |
| Total                                                                                               | 37                                                                                                                | 0                                                                                                                 | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                  |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
