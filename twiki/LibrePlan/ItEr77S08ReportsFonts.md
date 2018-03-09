<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr77S08ReportsFonts](ItEr77S08ReportsFonts "Topic revision: 2 (11 Sep 2012 - 08:49:58)") (11 Sep 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr77S08ReportsFonts?t=1520599882 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr77S08ReportsFonts "Attach an image or document to this topic")  

<span id="ItEr77S08ReportsFonts"></span> [ItEr77S08ReportsFonts](ItEr77S08ReportsFonts)
=======================================================================================

<span id="edittable1"></span>

|                        |                                                |
|------------------------|------------------------------------------------|
| Story summary          | Reports Fonts                                  |
| Iteration              | [ItEr77Week34To44](ItEr77Week34To44)           |
| FEA                    | [ItEr77S08ReportsFonts](ItEr77S08ReportsFonts) |
| Story Lead             |                                                |
| Next Story             |                                                |
| Passed acceptance test | No                                             |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

We need to add the dependency with `jasperreports-fonts` to fix the issue with the fonts in the PDFs and change the font type to use **DejaVu**.

Due to the dependency with `jasperreports-fonts` we have to upgrade JasperReports to version 4. So it was upgraded to the last version available 4.7.0.

Then the dependency with `jasperreports-fonts` has been added:

                <dependency>
                    <groupId>net.sf.jasperreports</groupId>
                    <artifactId>jasperreports-fonts</artifactId>
                    <version>4.0.0</version>
                </dependency>

And the reports have been modified to use the **DejaVu Sans** font:

       <style name="dejavu-sans" isDefault="true" fontName="DejaVu Sans" fontSize="8"/>

Updated documentation and dependencies in Debian and RPM packages to change **Free fonts** for **DejaVu fonts**.

Updated guide about how to create a new report with the previous changes: <http://www.libreplan.org/howto-create-a-new-report-in-libreplan.html>

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 11 Sep 2012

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

| [Tasks](ItEr77S08ReportsFonts?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr77S08ReportsFonts?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr77S08ReportsFonts?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr77S08ReportsFonts?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr77S08ReportsFonts?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr77S08ReportsFonts?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr77S08ReportsFonts?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr77S08ReportsFonts?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr77S08ReportsFonts?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr77S08ReportsFonts?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr77S08ReportsFonts?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| Task                                                                                     | 2                                                                                      | 3                                                                                        | 0                                                                                        | Low                                                                                     | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                               | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                | [Fix problem with fonts in reports exporting to PDF](AnA22S01ReportsFonts#TasK1)             |                                                                                               |                                                                                                 |                                                                                              |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
