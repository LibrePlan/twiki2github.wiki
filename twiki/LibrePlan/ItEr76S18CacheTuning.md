<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr76S18CacheTuning](ItEr76S18CacheTuning "Topic revision: 14 (20 Aug 2012 - 09:50:17)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr76S18CacheTuning?t=1520599874 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr76S18CacheTuning "Attach an image or document to this topic")  

<span id="ItEr76S18CacheTuning"></span> [ItEr76S18CacheTuning](ItEr76S18CacheTuning)
====================================================================================

<span id="edittable1"></span>

|                        |                                              |
|------------------------|----------------------------------------------|
| Story summary          | Cache Tuning                                 |
| Iteration              | [ItEr76Week01To33](ItEr76Week01To33)         |
| FEA                    | [ItEr76S18CacheTuning](ItEr76S18CacheTuning) |
| Story Lead             |                                              |
| Next Story             |                                              |
| Passed acceptance test | No                                           |

### <span id="Acceptance_Criteria"></span> Acceptance Criteria

-   Activate Second-Level Cache
    -   Measure perfomance improvements (check if there are cache hits)
-   Activate Batch-Fetching
    -   Check if there are less SQL queries
    -   Check with fetch strategies: *size = 2* and *subselect*

### <span id="Additional_Specification_Comment"></span> Additional Specification Comments

### <span id="Implementation_Notes"></span> Implementation Notes

-- [DiegoPino](/twiki/bin/view/Main/DiegoPino) - 19 Mar 2012

**Caches**

Entidades que tienen cachés activadas:

-   AdvanceType:nonstrict-read-write
-   AdvanceType:nonstrict-read-write
-   BaseCalendar:read-write
-   TypeOfWorkHours:nonstrict-read-write
-   Label:nonstrict-read-write
-   LabelType:nonstrict-read-write
-   labels:nonstrict-read-write
-   UnitType:nonstrict-read-write
-   Resource:read-write
-   criterionSatisfactions:read-write
-   Criterion:nonstrict-read-write
-   CriterionSatisfaction:read-write
-   CriterionType:nonstrict-read-write
-   criterions:nonstrict-read-write
-   WorkReportType:nonstrict-read-write

Did:

-   Read about second-level cache and batch fetching (read Hibernate's bible chapter about caches and batch fetching, plus several blogs).
-   Wrote the analysis story with all the information collected.
-   Created a project with several entities which were set to be cached.

-- [DiegoPino](/twiki/bin/view/Main/DiegoPino) - 26 Mar 2012

-   I managed to configure Hibernate for using second-level cache and logging the second cache activity to a file.
-   There are cache-hits for BaseCalendar.
-   TODO: Try other entities and find a way to measure the performance improvement.

**Cache hits**

-   AdvanceType:checked
-   BaseCalendar:checked
-   TypeOfWorkHours:checked
-   Label:checked
-   LabelType:checked
-   labels:checked
-   UnitType:checked
-   Resource:checked
    -   criterionSatisfactions:checked
-   Criterion:checked
-   CriterionSatisfaction:checked
-   CriterionType:checked
    -   criterions:checked
-   WorkReportType:checked

I checked that all the entities that have second-level cached configured are being cached and there are cache hits for all of them.

-- [DiegoPino](/twiki/bin/view/Main/DiegoPino) - 27 Mar 2012

-   Identify which entities could benefit the most from batch fetching.
-   Identify entities that have sets.
-   Activate batch-size=10 for all one-to-many sets in all Entitites.
-   When I opened my current project I got the following error in the Gantt view: "Failed to process invoke W\[V\] is undefined (TypeError[?](TypeError?topicparent=LibrePlan.ItEr76S18CacheTuning "Create this topic") )".
-   I had to fix a coding error in liquibase in order to launch [LibrePlan](LibrePlan).

-- [DiegoPino](/twiki/bin/view/Main/DiegoPino) - 28 Mar 2012

It seems batch-size="10" is not working for sets. I get a LazyInitializationException. Things to try:

-   Configurate batch\_fetch\_size at global level. hibernate.default\_batch\_fetch\_size.
-   Configure batch\_fetching for only one entity OrderElement[?](OrderElement?topicparent=LibrePlan.ItEr76S18CacheTuning "Create this topic") .

-- [DiegoPino](/twiki/bin/view/Main/DiegoPino) - 28 Mar 2012

It seems batch-size="10" is not working for sets. I get a LazyInitializationException. Things to try:

-   Configurate batch\_fetch\_size at global level. hibernate.default\_batch\_fetch\_size.
-   Configure batch\_fetching for only one entity OrderElement[?](OrderElement?topicparent=LibrePlan.ItEr76S18CacheTuning "Create this topic") .

-- [DiegoPino](/twiki/bin/view/Main/DiegoPino) - 18 Apr 2012

I did some benchmarking of the cache-tunning branch. I used Jmeter, following the instructions at:

<http://wiki.libreplan.orgItEr74S08DeployFramework>

Here are the results:

-   [without-cache-tunning.csv](/twiki/pub/LibrePlan/ItEr76S18CacheTuning/before-cache-tunning.csv): Without cache tunning (commit: 7c91d)
-   [with-cache-tunning.csv](/twiki/pub/LibrePlan/ItEr76S18CacheTuning/after-cache-tunning.csv): With cache tunning

I executed the tests twice and the results are identical. I notice a big improvement on the **MAX** value and **Standard Deviation** with cache-tunning, the other values improve only a bit or are almost identical.

The results are apparently better using cache-tunnning and batch-fetching, specially the standard deviation, but I don't fully understand what each parameter means. I was reading about it here: [Some thoughts on stress testing with JMeter](http://nico.vahlas.eu/2010/03/30/some-thoughts-on-stress-testing-web-applications-with-jmeter-part-2/)

-- [DiegoPino](/twiki/bin/view/Main/DiegoPino) - 16 May 2012

I have been reading about JMeter, how to understand the results, etc. What puzzled me a bit was that with the given results I couldn't understand if the performance improved or not. I was looking for something like *response time* but couldn't find it.

The columns *average*, *aggregate\_report\_min* and *aggregate\_report\_max* are a measure of the response time for each use case. With the caches the average of these results improve a bit but what improves the most is the *max* value. As the *max* value decreases significantly the *standard deviation* (varianza) decreases a lot too.

In conclusion, with the adjustments done the results are much better and is worth to push these patches to master.

**Summary**

Summary of the results *without cache* and *with cache*.

| [aggregate\_report\_count](ItEr76S18CacheTuning?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [average](ItEr76S18CacheTuning?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [aggregate\_report\_min](ItEr76S18CacheTuning?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [aggregate\_report\_max](ItEr76S18CacheTuning?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [aggregate\_report\_stddev](ItEr76S18CacheTuning?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [aggregate\_report\_error%](ItEr76S18CacheTuning?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [aggregate\_report\_rate](ItEr76S18CacheTuning?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [aggreg\_report\_bandwidth](ItEr76S18CacheTuning?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [average\_bytes](ItEr76S18CacheTuning?sortcol=8;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| 520                                                                                                        | 2                                                                                         | 1                                                                                                        | 34                                                                                                       | 2.7873014828347897                                                                                          | 1.0                                                                                                         | 2.0230156939332873                                                                                        | 2.934934241048156                                                                                           | 1485.5903846153847                                                                               |
| 521                                                                                                        | 2                                                                                         | 0                                                                                                        | 9                                                                                                        | 0.9711978332274673                                                                                          | 1.0                                                                                                         | 1.9918338634695378                                                                                        | 2.8898175199661273                                                                                          | 1485.6525911708254                                                                               |
| \-                                                                                                         | 0%                                                                                        | 100%                                                                                                     | 75%                                                                                                      | 65%                                                                                                         | \-                                                                                                          | \-                                                                                                        | \-                                                                                                          | \-                                                                                               |

Explanation:

-   **Aggregate report count**. It's the number of use cases executed. According to <http://wiki.libreplan.orgItEr74S08DeployFramework>, Oscar recommended to execute 60 samples for each use case. Both tests, executed a similar number of samples (520 vs 521, a difference of 1).
-   **Average**. It's the average response time. On average there is no gain.
-   **Aggregate\_report\_min**. It's the min response time. With cache the min is 0, without cache 1.
-   **Aggregate\_report\_max**. It's the max response time. With cache the max is 9, without cache 34, so there's a 75% gain (34 - 9 / 34)
-   **Aggregate\_report\_stddev**. Standard deviation. Without cache was high because the the average is 2 and the min and max are 1 and 34 respectively.

As with caches the max value is considerably reduced, the standard deviation is reduced too. There's a 65%.

Times are in milliseconds. More info here: [JMeter Aggregate Report](https://jmeter.apache.org/usermanual/component_reference.html#Aggregate_Report)

-- [DiegoPino](/twiki/bin/view/Main/DiegoPino) - 16 May 2012

|     |     |
|-----|-----|
|     |     |

### <span id="Delay_Causes"></span> Delay Causes

### <span id="Final_or_Pending_Considerations"></span> Final or Pending Considerations

|     |     |
|-----|-----|
|     |     |

### <span id="Commits"></span> Commits

%RPSHOWGITCOMMITS%

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](ItEr76S18CacheTuning?sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [Est](ItEr76S18CacheTuning?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent](ItEr76S18CacheTuning?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [To do](ItEr76S18CacheTuning?sortcol=3;table=3;up=0#sorted_table "Sort by this column") | [Risk](ItEr76S18CacheTuning?sortcol=4;table=3;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr76S18CacheTuning?sortcol=5;table=3;up=0#sorted_table "Sort by this column") | [Developer](ItEr76S18CacheTuning?sortcol=6;table=3;up=0#sorted_table "Sort by this column") | [Task Name](ItEr76S18CacheTuning?sortcol=7;table=3;up=0#sorted_table "Sort by this column") | [Start Date](ItEr76S18CacheTuning?sortcol=8;table=3;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr76S18CacheTuning?sortcol=9;table=3;up=0#sorted_table "Sort by this column") | [End Date](ItEr76S18CacheTuning?sortcol=10;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Task                                                                                    | 35                                                                                    | 32                                                                                      | 0                                                                                       | Low                                                                                    | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                              | [DiegoPino](/twiki/bin/view/Main/DiegoPino)                                                 | Implementation                                                                              | 12/03/2011                                                                                   | 23/03/2011                                                                                     | 24/05/2012                                                                                  |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr76S18CacheTuning?sortcol=0;table=4;up=0#sorted_table "Sort by this column") | [Spent in XpTracker](ItEr76S18CacheTuning?sortcol=1;table=4;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr76S18CacheTuning?sortcol=2;table=4;up=0#sorted_table "Sort by this column") | [Ok?](ItEr76S18CacheTuning?sortcol=3;table=4;up=0#sorted_table "Sort by this column") |
|----------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| [DiegoPino](/twiki/bin/view/Main/DiegoPino)                                            | 32                                                                                                   | 0                                                                                                    | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                     |
| Total                                                                                  | 32                                                                                                   | 0                                                                                                    | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                     |

------------------------------------------------------------------------

[![](/twiki/pub/TWiki/TWikiDocGraphics/toggleopen.gif)Attachments](#) [![](/twiki/pub/TWiki/TWikiDocGraphics/toggleclose.gif)Attachments](#)

| [I](ItEr76S18CacheTuning?sortcol=0;table=5;up=0#sorted_table "Sort by this column") | [Attachment](ItEr76S18CacheTuning?sortcol=1;table=5;up=0#sorted_table "Sort by this column")   | [Action](ItEr76S18CacheTuning?sortcol=2;table=5;up=0#sorted_table "Sort by this column")                                                                     | [Size](ItEr76S18CacheTuning?sortcol=3;table=5;up=0#sorted_table "Sort by this column") | [Date](ItEr76S18CacheTuning?sortcol=4;table=5;up=0#sorted_table "Sort by this column") | [Who](ItEr76S18CacheTuning?sortcol=5;table=5;up=0#sorted_table "Sort by this column") | [Comment](ItEr76S18CacheTuning?sortcol=6;table=5;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| ![else](/twiki/pub/TWiki/TWikiDocGraphics/else.gif)csv                              | [after-cache-tunning.csv](/twiki/pub/LibrePlan/ItEr76S18CacheTuning/after-cache-tunning.csv)   | [manage](/twiki/bin/attach/LibrePlan/ItEr76S18CacheTuning?filename=after-cache-tunning.csv;revInfo=1 "change, update, previous revisions, move, delete...")  | 1.2 K                                                                                  | 18 Apr 2012 - 16:09                                                                    | [DiegoPino](/twiki/bin/view/Main/DiegoPino)                                           | With cache tunning                                                                        |
| ![else](/twiki/pub/TWiki/TWikiDocGraphics/else.gif)csv                              | [before-cache-tunning.csv](/twiki/pub/LibrePlan/ItEr76S18CacheTuning/before-cache-tunning.csv) | [manage](/twiki/bin/attach/LibrePlan/ItEr76S18CacheTuning?filename=before-cache-tunning.csv;revInfo=1 "change, update, previous revisions, move, delete...") | 1.2 K                                                                                  | 18 Apr 2012 - 16:08                                                                    | [DiegoPino](/twiki/bin/view/Main/DiegoPino)                                           | Without cache tunning (7c91d)                                                             |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
