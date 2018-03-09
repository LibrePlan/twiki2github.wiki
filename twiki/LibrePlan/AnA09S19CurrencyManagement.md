<span id="PageTop"></span> [TWiki](/twiki/bin/view/Main/WebHome)&gt;![](/twiki/pub/TWiki/TWikiDocGraphics/web-bg-small.gif) [LibrePlan Web](WebHome)&gt;[AnA09S19CurrencyManagement](AnA09S19CurrencyManagement "Topic revision: 1 (26 Apr 2012 - 13:35:32)") (26 Apr 2012, [ManuelRego](/twiki/bin/view/Main/ManuelRego))[Edit](AnA09S19CurrencyManagement?t=1520599790 "Edit this topic text")[Attach](/twiki/bin/attach/LibrePlan/AnA09S19CurrencyManagement "Attach an image or document to this topic")  

<span id="AnA09S19CurrencyManagement"></span> [AnA09S19CurrencyManagement](AnA09S19CurrencyManagement)
======================================================================================================

<span id="edittable1"></span>

|                        |                                                          |
|------------------------|----------------------------------------------------------|
| Story summary          | Currency Managment                                       |
| Iteration              | [AnA08Usability](AnA08Usability)                         |
| FEA                    | [AnA09S19CurrencyManagement](AnA09S19CurrencyManagement) |
| Story Lead             |                                                          |
| Next Story             |                                                          |
| Passed acceptance test | No                                                       |

### <span id="Tasks"></span> Tasks

<span id="TasK1"></span>

#### <span id="Add_option_to_choose_LibrePlan_c"></span> Add option to choose LibrePlan currency in configuration window

1) Modify entity **Configuration** to add 2 new fields:

-   `currencyCode`: String (default value `EUR`). This will store the code of the configured [Currency](http://docs.oracle.com/javase/1.5.0/docs/api/java/util/Currency.html). For example: `EUR`, `USD`, ...
-   `currencySymbol`: String (default value ``). The symbol for the configured currency. For example: ``, `$`, ...

2) Add a new combo after *Company logo URL* entry with the following information:

-   Label: **Currency**
-   Data (alphabetically sorted):

        EUR - 
        USD - $
        ...

This combo will show as selected the currency matching with the new field `currencyCode`. Once, the combo is modified and the configuration saved **both fields** `currencyCode` and `currencySymbol` will be updated.

In order to extract the **list of currencies** we should use the following code:

        public static Map<String, String> getAllCurrencies() {
            Map<String, String> currencies = new HashMap<String, String>();
            for (Locale locale : Locale.getAvailableLocales()) {
                if (StringUtils.isNotBlank(locale.getCountry())) {
                    Currency currency = Currency.getInstance(locale);
                    currencies.put(currency.getCurrencyCode(),
                            currency.getSymbol(locale));
                }
            }

            return currencies;
        }

<span id="TasK2"></span>

#### <span id="Replace_use_of_euro_for_the_conf"></span> Replace use of euro for the configured currency

Review all the places (reports included) where **€ or EUR or euro/s** is used and replace it for the `currencySymbol` from configuration.

### <span id="User_stories"></span> User stories

-   [ItEr76S25CurrencyManagement](ItEr76S25CurrencyManagement)

### <span id="Tasks_in_this_story"></span> Tasks in this story

<span id="edittable2"></span>

| [Tasks](AnA09S19CurrencyManagement?sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [Est](AnA09S19CurrencyManagement?sortcol=1;table=2;up=0#sorted_table "Sort by this column") | [Spent](AnA09S19CurrencyManagement?sortcol=2;table=2;up=0#sorted_table "Sort by this column") | [To do](AnA09S19CurrencyManagement?sortcol=3;table=2;up=0#sorted_table "Sort by this column") | [Risk](AnA09S19CurrencyManagement?sortcol=4;table=2;up=0#sorted_table "Sort by this column") | [Reviewer](AnA09S19CurrencyManagement?sortcol=5;table=2;up=0#sorted_table "Sort by this column") | [Developer](AnA09S19CurrencyManagement?sortcol=6;table=2;up=0#sorted_table "Sort by this column") | [Task Name](AnA09S19CurrencyManagement?sortcol=7;table=2;up=0#sorted_table "Sort by this column")   | [Start Date](AnA09S19CurrencyManagement?sortcol=8;table=2;up=0#sorted_table "Sort by this column") | [Est End Date](AnA09S19CurrencyManagement?sortcol=9;table=2;up=0#sorted_table "Sort by this column") | [End Date](AnA09S19CurrencyManagement?sortcol=10;table=2;up=0#sorted_table "Sort by this column") |
|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Task                                                                                          | 2                                                                                           | 2                                                                                             | 0                                                                                             | Low                                                                                          | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                    | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                     | [Add option to choose LibrePlan currency in configuration window](AnA09S19CurrencyManagement#TasK1) |                                                                                                    |                                                                                                      |                                                                                                   |
| Task                                                                                          | 3                                                                                           | 3                                                                                             | 0                                                                                             | Low                                                                                          | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                    | [ManuelRego](/twiki/bin/view/Main/ManuelRego)                                                     | [Replace use of euro for the configured currency](AnA09S19CurrencyManagement#TasK2)                 |                                                                                                    |                                                                                                      |                                                                                                   |

Copyright (c) by the contributing authors. All material on this collaboration platform is the property of the contributing authors.
