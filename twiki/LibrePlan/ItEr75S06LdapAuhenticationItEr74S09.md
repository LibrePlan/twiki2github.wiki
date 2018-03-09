<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[ItEr75S06LdapAuhenticationItEr74S09](ItEr75S06LdapAuhenticationItEr74S09 "Topic revision: 9 (20 Aug 2012 - 09:52:54)") (20 Aug 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](ItEr75S06LdapAuhenticationItEr74S09?t=1520599857 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/ItEr75S06LdapAuhenticationItEr74S09 "Attach an image or document to this topic")  

<span id="ItEr75S06LdapAuhenticationItEr74"></span> [ItEr75S06LdapAuhenticationItEr74S09](ItEr75S06LdapAuhenticationItEr74S09)
==============================================================================================================================

<span id="edittable1"></span>

|                        |                                                                            |
|------------------------|----------------------------------------------------------------------------|
| Story summary          | LDAP authentication                                                        |
| Iteration              | [ItEr75week25To52](ItEr75week25To52)                                       |
| FEA                    | [ItEr75S06LdapAuhenticationItEr74S09](ItEr75S06LdapAuhenticationItEr74S09) |
| Story Lead             |                                                                            |
| Next Story             |                                                                            |
| Passed acceptance test | No                                                                         |

**Acceptance Criteria**

**Additional Specification Comments**

**Implementation Notes**

We added a method(getLoggedUser()) in the class SecurityUtils[?](SecurityUtils?topicparent=LibrePlan.ItEr75S06LdapAuhenticationItEr74S09 "Create this topic") that retrieves the user logged in the application.

-- [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) - 24 Jun 2011

Updated branch to work with current master.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 30 Jun 2011

Refactorized `retriveUser` method in `LDAPCustomAuthenticationProvider`.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 05 Jul 2011

Updated branch to current master.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 07 Jul 2011

Merged LDAP branch in master.

-- [ManuelRego](/twiki/bin/view/Main/ManuelRego) - 11 Jul 2011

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

| [Tasks](ItEr75S06LdapAuhenticationItEr74S09?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](ItEr75S06LdapAuhenticationItEr74S09?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](ItEr75S06LdapAuhenticationItEr74S09?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](ItEr75S06LdapAuhenticationItEr74S09?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](ItEr75S06LdapAuhenticationItEr74S09?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](ItEr75S06LdapAuhenticationItEr74S09?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](ItEr75S06LdapAuhenticationItEr74S09?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](ItEr75S06LdapAuhenticationItEr74S09?sortcol=7;table=2;up=0#sorted_table "Sort by this column") | [Start Date](ItEr75S06LdapAuhenticationItEr74S09?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](ItEr75S06LdapAuhenticationItEr74S09?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](ItEr75S06LdapAuhenticationItEr74S09?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| Task                                                                                                   | 10                                                                                                   | 10                                                                                                     | 0                                                                                                      | Low                                                                                                   | [JavierMoran](/twiki/bin/view/Main/JavierMoran)                                                           | [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino)  | [Match the LDAP roles with the LibrePlan permissions](AnA04S06LdapAuthentication#TasK6)                    |                                                                                                             |                                                                                                               |                                                                                                            |

### <span id="Total_Hours_in_this_Story"></span> Total Hours in this Story

| [User](ItEr75S06LdapAuhenticationItEr74S09?sortcol=0;table=3;up=0#sorted_table "Sort by this column")     | [Spent in XpTracker](ItEr75S06LdapAuhenticationItEr74S09?sortcol=1;table=3;up=0#sorted_table "Sort by this column") | [Spent in phpReport](ItEr75S06LdapAuhenticationItEr74S09?sortcol=2;table=3;up=0#sorted_table "Sort by this column") | [Ok?](ItEr75S06LdapAuhenticationItEr74S09?sortcol=3;table=3;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| [IgnacioDiaz](/twiki/bin/view/Main/IgnacioDiaz) [CristinaAlvarino](/twiki/bin/view/Main/CristinaAlvarino) | 10                                                                                                                  | 0                                                                                                                   | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                    |
| Total                                                                                                     | 10                                                                                                                  | 0                                                                                                                   | ![ALERT!](/twiki/pub/TWiki/TWikiDocGraphics/warning.gif "ALERT!")                                    |

------------------------------------------------------------------------

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
