<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[WebPreferences](WebPreferences "Topic revision: 21 (29 Nov 2011 - 18:05:42)") (29 Nov 2011, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](WebPreferences?t=1520599906 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/WebPreferences "Attach an image or document to this topic")  

<span id="LibrePlan_Web_Preferences"></span><span id="_LibrePlan_Web_Preferences"></span> LibrePlan Web Preferences
===================================================================================================================

The following settings are ***web preferences*** of the [LibrePlan](WebHome) web. These preferences overwrite the ***site-level preferences*** in [TWiki.TWikiPreferences](/twiki/bin/view/TWiki/TWikiPreferences) and [Main.TWikiPreferences](/twiki/bin/view/Main/TWikiPreferences), and can be overwritten by ***user preferences*** (your personal topic, eg: [TWikiGuest](/twiki/bin/view/Main/TWikiGuest) in the [Main](/twiki/bin/view/Main/WebHome) web).

-   [Web Preferences Settings](#Web_Preferences_Settings)
-   [Help on Preferences](#Help_on_Preferences)
-   [Related Topics](#Related_Topics)
-   [Tools](#Tools)

<span id="Web_Preferences_Settings"></span> Web Preferences Settings
--------------------------------------------------------------------

These settings override the defaults for this web only. See [full list of defaults with explanation](/twiki/bin/view/TWiki/TWikiPreferences#DefaultWebPreferences). Many of the settings below are commented out. Remove the \# sign to enable a local customisation.

-   PhpReport Project data:
    -   Set PROJECTNAME = [LibrePlan](LibrePlan)
    -   Set PROJECTTYPE = \*
    -   Set PROJECTCUSTOMER = Igalia

<!-- -->

-   List of topics of the LibrePlan web:
    -   \#Set WEBTOPICLIST = [Changes](WebChanges)  \|  [Index](WebIndex)  \|  [Search](WebSearch)  \|  Go

 \#DDDDDD 

-   Web-specific background color: (Pick a lighter one of the [StandardColors](/twiki/bin/view/TWiki/StandardColors)).
    -   Set WEBBGCOLOR = \#DDDDDD
    -   ***Note:*** This setting is automatically configured when you create a web

<!-- -->

-   Image, URL and alternate tooltip text of web's logo.  
    ***Note:*** Don't add your own local logos to the [TWikiLogos](/twiki/bin/view/TWiki/TWikiLogos) topic; create your own logos topic instead.
    -   Set WEBLOGOIMG = ![librePlanLogo.png](http://www.libreplan.com/fileadmin/templates/libreplan/i/librePlanLogo.png)
    -   Set WEBLOGOURL = <http://www.libreplan.com/>
    -   Set WEBLOGOALT = [LibrePlan](LibrePlan) - Open Web Planning

<!-- -->

-   List this web in the [SiteMap](/twiki/bin/view/TWiki/SiteMap). If you want the web listed, then set SITEMAPLIST to `on`, do not set NOSEARCHALL, and add the "what" and "use to..." description for the site map. Use links that include the name of the web, i.e. LibrePlan.Topic links.  
    ***Note:*** Unlike other variables, the setting of SITEMAPLIST is **not** inherited from parent webs. It has to be set in **every** web that is to be listed in the [SiteMap](/twiki/bin/view/TWiki/SiteMap)  
    -   Set SITEMAPLIST = on
    -   Set SITEMAPWHAT =
    -   Set SITEMAPUSETO =
    -   ***Note:*** Above settings are automatically configured when you create a web

<!-- -->

-   Exclude web from a `web="all"` search: (Set to `on` for hidden webs).
    -   Set NOSEARCHALL =
    -   ***Note:*** This setting is automatically configured when you create a web

<!-- -->

-   Prevent automatic linking of [WikiWords](/twiki/bin/view/TWiki/WikiWord) and acronyms (if set to `on`); link WikiWords (if empty); can be overwritten by web preferences:
    -   \#Set NOAUTOLINK =
    -   ***Note:*** You can still use the `[[...][...]]` syntax to link topics if you disabled WikiWord linking. The `<noautolink> ... </noautolink>` syntax can be used to prevents links within a block of text.

<!-- -->

-   Default template for **new topics** for this web:
    -   [WebTopicEditTemplate](WebTopicEditTemplate): Default template for new topics in this web. (Site-level is used if topic does not exist)
    -   [TWiki.WebTopicEditTemplate](/twiki/bin/view/TWiki/WebTopicEditTemplate): Site-level default topic template

<!-- -->

-   Comma separated list of **forms** that can be attached to topics in this web. See [TWikiForms](/twiki/bin/view/TWiki/TWikiForms) for more information.
    -   Set WEBFORMS =

<!-- -->

-   Users or groups who ***are not*** / ***are*** allowed to ***view*** / ***change*** / ***rename*** topics in the LibrePlan web: (See [TWikiAccessControl](/twiki/bin/view/TWiki/TWikiAccessControl)).
    -   Set DENYWEBVIEW =
    -   Set ALLOWWEBVIEW =
    -   Set DENYWEBCHANGE =
    -   Set ALLOWWEBCHANGE =
    -   Set DENYWEBRENAME =
    -   Set ALLOWWEBRENAME =

<!-- -->

-   Users or groups allowed to change or rename this WebPreferences topic: (e.g., [TWikiAdminGroup](/twiki/bin/view/Main/TWikiAdminGroup))
    -   Set ALLOWTOPICCHANGE =
    -   Set ALLOWTOPICRENAME =

<!-- -->

-   Web preferences that are **not** allowed to be overridden by user or topic preferences:
    -   Set FINALPREFERENCES = NOSEARCHALL, ATTACHFILESIZELIMIT, WIKIWEBMASTER, WEBCOPYRIGHT, WEBTOPICLIST, DENYWEBVIEW, ALLOWWEBVIEW, DENYWEBCHANGE, ALLOWWEBCHANGE, DENYWEBRENAME, ALLOWWEBRENAME

<span id="Help_on_Preferences"></span> Help on Preferences
----------------------------------------------------------

-   A preference setting is defined by:  
    `3 or 6 spaces * Set NAME = value`  
    Example:
    -   Set WEBBGCOLOR = \#FFFFC0
-   A preferences setting can be disabled with a \# sign. Remove the \# sign to enable a local customisation. Example:  
    -   \#Set DENYWEBCHANGE = [UnknownUser](/twiki/bin/view/Main/UnknownUser)
-   Preferences are used as [TWikiVariables](/twiki/bin/view/TWiki/TWikiVariables) by enclosing the name in percent signs. Example:
    -   When you write variable `%WEBBGCOLOR%` , it gets expanded to `#DDDDDD`
-   The sequential order of the preference settings is significant. Define preferences that use other preferences first, i.e. set `WEBCOPYRIGHT` before `WIKIWEBMASTER` since `%WEBCOPYRIGHT%` uses the `%WIKIWEBMASTER%` variable.
-   You can introduce your own preferences variables and use them in your topics and templates.

<span id="Related_Topics"></span> Related Topics
------------------------------------------------

-   [TWiki.TWikiPreferences](/twiki/bin/view/TWiki/TWikiPreferences), [Main.TWikiPreferences](/twiki/bin/view/Main/TWikiPreferences) - site-level preferences
-   [TWikiUsers](/twiki/bin/view/Main/TWikiUsers) - list of user topics. User topics can have optional user preferences
-   [TWikiVariables](/twiki/bin/view/TWiki/TWikiVariables) - list of common `%VARIABLES%`
-   [TWikiAccessControl](/twiki/bin/view/TWiki/TWikiAccessControl) - explains how to restrict access by users or groups

<span id="Tools"></span> Tools
------------------------------

-   ![move](/twiki/pub/TWiki/TWikiDocGraphics/move.gif) **Rename, move or delete this web:**
    -   **[Rename/move/delete web...](/twiki/bin/rename/LibrePlan/WebPreferences?action=renameweb)**, looking for references in *all public webs* - See also: [ManagingWebs](/twiki/bin/view/TWiki/ManagingWebs)

[![](/twiki/pub/TWiki/TWikiDocGraphics/toggleopen.gif)Attachments](#) [![](/twiki/pub/TWiki/TWikiDocGraphics/toggleclose.gif)Attachments](#)

| [I](WebPreferences?sortcol=0;table=1;up=0#sorted_table "Sort by this column") | [Attachment](WebPreferences?sortcol=1;table=1;up=0#sorted_table "Sort by this column") | [Action](WebPreferences?sortcol=2;table=1;up=0#sorted_table "Sort by this column")                                                        | [Size](WebPreferences?sortcol=3;table=1;up=0#sorted_table "Sort by this column") | [Date](WebPreferences?sortcol=4;table=1;up=0#sorted_table "Sort by this column") | [Who](WebPreferences?sortcol=5;table=1;up=0#sorted_table "Sort by this column") | [Comment](WebPreferences?sortcol=6;table=1;up=0#sorted_table "Sort by this column") |
|-------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| ![bmp](/twiki/pub/TWiki/TWikiDocGraphics/bmp.gif)ico                          | [favicon.ico](/twiki/pub/LibrePlan/WebPreferences/favicon.ico)                         | [manage](/twiki/bin/attach/LibrePlan/WebPreferences?filename=favicon.ico;revInfo=1 "change, update, previous revisions, move, delete...") | 16.6 K                                                                           | 29 Nov 2011 - 17:51                                                              | [LorenzoTilve](/twiki/bin/view/Main/LorenzoTilve)                               | placeholder favicon                                                                 |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
