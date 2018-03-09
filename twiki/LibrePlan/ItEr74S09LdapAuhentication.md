<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr74S09LdapAuhentication](ItEr74S09LdapAuhentication "Topic revision: 9 (20 Aug 2012 - 09:52:53)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr74S09LdapAuhentication?t=1520599854 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr74S09LdapAuhentication "Attach an image or document to this topic")  

<span id="ItEr74S09LdapAuhentication"></span> [ItEr74S09LdapAuhentication](ItEr74S09LdapAuhentication)
======================================================================================================

<span id="edittable1"></span>

|                        |                                                          |
|------------------------|----------------------------------------------------------|
| Story summary          | Ldap authentication capabilities                         |
| Iteration              | [ItEr74week14To24](ItEr74week14To24)                     |
| FEA                    | [ItEr74S09LdapAuhentication](ItEr74S09LdapAuhentication) |
| Story Lead             |                                                          |
| Next Story             |                                                          |
| Passed acceptance test | No                                                       |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

It is needed to have an LDAP server to test this implementation.

Configuration of LDAP connection is made through Configuration window.

Users of LDAP will be imported with ADMINISTRATOR role. This must be changed in the future.

-- [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) - 30 May 2011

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

| [Tasks](ItEr74S09LdapAuhentication?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr74S09LdapAuhentication?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr74S09LdapAuhentication?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr74S09LdapAuhentication?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr74S09LdapAuhentication?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr74S09LdapAuhentication?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr74S09LdapAuhentication?sortcol=6;table=2;up=0#sorted_table "Sort by this column")         | [Task Name](ItEr74S09LdapAuhentication?sortcol=7;table=2;up=0#sorted_table "Sort by this column")                    | [Start Date](ItEr74S09LdapAuhentication?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr74S09LdapAuhentication?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr74S09LdapAuhentication?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Task                                                                                          | 20                                                                                          | 29                                                                                            | 0                                                                                             | Low                                                                                          | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                  | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) | [Develope/configure handler for LDAP authentication](AnA04S06LdapAuthentication#TasK1)                               | 13/05/2011                                                                                         |                                                                                                      | 20/05/2011                                                                                        |
| Task                                                                                          | 20                                                                                          | 20                                                                                            | 0                                                                                             | Low                                                                                          | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                  | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) | [Interface for configuring the the LDAP connection and authentication parameters.](AnA04S06LdapAuthentication#TasK2) | 13/05/2011                                                                                         |                                                                                                      | 20/05/2011                                                                                        |
| Task                                                                                          | 20                                                                                          | 21                                                                                            | 0                                                                                             | Low                                                                                          | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                  | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) | [Develope a composite handler LDAP/Database](AnA04S06LdapAuthentication#TasK3)                                       | 23/05/2011                                                                                         |                                                                                                      | 05/07/2011                                                                                        |
| Task                                                                                          | 20                                                                                          | 12                                                                                            | 0                                                                                             | Low                                                                                          | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                  | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) | [LDAP import of users](AnA04S06LdapAuthentication#TasK4)                                                             | 27/05/2011                                                                                         |                                                                                                      | 03/06/2011                                                                                        |
| Task                                                                                          | 20                                                                                          | 10                                                                                            | 0                                                                                             | Low                                                                                          | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                  | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) | [Support for two types of users](AnA04S06LdapAuthentication#TasK5)                                                   | 27/05/2011                                                                                         |                                                                                                      | 03/06/2011                                                                                        |
| Task                                                                                          | 20                                                                                          | 57                                                                                            | 0                                                                                             | Low                                                                                          | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                  | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) | [Match the LDAP roles with the LibrePlan permissions](AnA04S06LdapAuthentication#TasK6)                              | 03/06/2011                                                                                         |                                                                                                      | 08/07/2011                                                                                        |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr74S09LdapAuhentication?sortcol=0;table=3;up=0#sorted_table "Sort by this column")              | [Spent in XpTracker](ItEr74S09LdapAuhentication?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr74S09LdapAuhentication?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr74S09LdapAuhentication?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) | 149                                                                                                        | 0                                                                                                          | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                           |
| Total                                                                                                     | 149                                                                                                        | 0                                                                                                          | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                           |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
