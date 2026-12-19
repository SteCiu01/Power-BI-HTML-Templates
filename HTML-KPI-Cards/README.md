# HTML KPI Cards

Collection of DAX-HTML-CSS custom KPI cards. 

## What is currently available?

**1 - Two Metrics KPI Cards with Tabular Details (Quarterly and Monthly)**

<img width="30%" alt="Two-metric KPI cards with sales and quantity mini-charts" src="https://github.com/user-attachments/assets/fb01dcfc-230b-4196-adbe-65d5bd4ccfbe" /> <img width="30%" alt="Quarterly sales detail table with actuals, prior-year values and variance" src="https://github.com/user-attachments/assets/330e01fd-d2af-445b-a141-eedca44e90ce" />

This visual is directly linked to two metrics (Total Sales $ and Total Quantity Sold), it displays a "Current" value, vs. a "Previous Period / Comparison" value. It has Quarterly and Monthly views, and with a click it is possible to display details for each quarter/month in a tabular format.

**2 - One Metrics KPI Card with Tabular Details (Quarterly and Monthly)**

<img width="60%" alt="Single-metric quantity card and quarterly detail table" src="https://github.com/user-attachments/assets/2fe74681-dfaf-457f-b893-4a6faf80311f" />

This visual is linked to the standardized measures for measures selector [Actual] and [SPLY], so it is possible dynamically switch between Total Sales $ and Total Quantity Sold. It displays a "Current" value, vs. a "Previous Period / Comparison" value. It has Quarterly and Monthly views, and with a click it is possible to display details for each quarter/month in a tabular format.

**3 - One Metrics KPI Card with Waterfall Mini-Chart Details (Quarterly and Monthly)**

<img width="30%" alt="Single-metric sales card with a quarterly variance mini-chart" src="https://github.com/user-attachments/assets/1963ea87-c828-4655-892e-d64146e4af75" /> <img width="30%" alt="Expanded sales card with a quarterly variance waterfall" src="https://github.com/user-attachments/assets/eb2a5f92-751d-42b3-ad3f-7fc964f6b272" />

This visual is linked to the standardized measures for measures selector [Actual] and [SPLY], so it is possible dynamically switch between Total Sales $ and Total Quantity Sold. It displays a "Current" value, vs. a "Previous Period / Comparison" value. It has Quarterly and Monthly views, and with a click it is possible to display details for each quarter/month in a waterfall chart. The waterfall chart has a hover effect that shows all the details for each data point.

## How to use it

**⚙️ Step 1: Download the template**

[📥 Download Here](https://github.com/SteCiu01/Power-BI-HTML-Templates/raw/refs/heads/main/HTML-KPI-Cards/HTML%20KPI%20Cards%20Templates.pbix)

**⚙️ Step 2: Create the metric selector table (single-metric cards only)**

This is a necessary step for those cards that display one measure only and a switch between measures is necessary

Create a calculated table in your model that will act as a measure selector parameter, using the following DAX code:

```
Measures-Selector = 
DATATABLE (
    "Measure", STRING,
    "Order", INTEGER,
    {
        { "Total Sales ($)", 0 },
        { "Total Qty Sold", 1 }
    }
)
```
Guidelines
- Use user-friendly names for the measures
- For example, if your actual measure is called [tot_sales_usd], expose it as "Total Sales ($)"
- Create as many rows as the measures you need to use in this visual

**⚙️ Step 3: Create the `[Actual]` and `[SPLY]` measures (single-metric cards only)**

Update the sample table and measure references to match your editable destination model. In DAX Query View, select **Update model: Add new measure** for each new measure, or review the changes and select **Update model with changes** to apply them together. The second option can also overwrite existing measures.

**Run** does not save measures to the model. To test the definitions as a query, add an `EVALUATE` statement. Alternatively, use **New measure** and enter each definition as `Measure name = expression`.

[Microsoft Learn: DAX Query View](https://learn.microsoft.com/en-us/power-bi/transform-model/dax-query-view)

```
DEFINE

// Metrics Measures to modify, see guidelines

    MEASURE 'MeasuresTable'[Actual] = SWITCH(
    TRUE(),
    SELECTEDVALUE('Measures-Selector'[Order]) = 0, [Total Sales $],
    SELECTEDVALUE('Measures-Selector'[Order]) = 1, [Total Sales Qty]
)
    MEASURE 'MeasuresTable'[SPLY] = SWITCH(
    TRUE(),
    SELECTEDVALUE('Measures-Selector'[Order]) = 0, [SPLY Sales $],
    SELECTEDVALUE('Measures-Selector'[Order]) = 1, [SPLY Sales Qty]
)
```
Guidelines
- These measures are based on the parameter table we created earlier.
- The structure is set so that when the parameter is used in a slicer, the correct measure is displayed based on the selection.
- In our template we set in the parameter the possibility to switch between Total Sales ($) and Total Qty Sold, therefore for both metrics we need Actual and SPLY.
- Replace the 4 sample measures of the template ([Total Sales $], [Total Sales Qty], [SPLY Sales $], [SPLY Sales Qty]) with your measures that you have referenced in the parameter table.

**⚙️ Step 4: Adapt the HTML measures**

In each measure there are 2 sections to be amended:

**Formatting Section**

This section allows to customise the visual appearance, choosing font size, dimension, visual size, etc. There are in-measures comments to guide you in this process, to know exactly what to change, if needed.

**Data Section**

This section allows to bring in your data into the visual. You can do it in 2 ways:
- Paste the measure in your model, then going through the code and manually change the reference to your tables/measures.
- Change the name of the tables/measures in the .pbix template you downloaded before copying and pasting the html measures in your data model.

**Customizing the two-metric KPI cards**

Start with the monthly and quarterly DAX measures. Use the **Formatting** section to adjust the card’s appearance, and the **Data** section to connect your model. Update the references in both measures so switching between months and quarters uses your data in either view. For standard customization, leave the HTML generation logic unchanged.

**⚙️ Step 5: Create the field parameter for the monthly and quarterly views**

In Power BI Desktop, select **Modeling → New parameter → Fields** and choose the monthly and quarterly HTML measures. [Microsoft Learn: Field parameters](https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-field-parameters).

There should be one field parameter for each visual. See below example for the One Metrics KPI Card with Tabular Details:

```
Single Metric KPIs Table Switcher Q-M = {
    ("Q", NAMEOF('MeasuresTable'[HTML KPI Card and Table - Quarterly - Single Metric]), 0),
    ("M", NAMEOF('MeasuresTable'[HTML KPI Card and Table - Monthly - Single Metric]), 1)
}
```

If you have multiple cards visuals in one report you can create a Master M-Q switcher and then create a "mini-model" between switchers:

```
Master Switcher Q-M = 
DATATABLE (
    "TimeFrame", STRING,
    "Order", INTEGER,
    {
        { "M", 1 },
        { "Q", 0 }
    }
)
```

Then the model should be as follows: 

<img width="40%" alt="Power BI model linking a shared month/quarter selector to three card-specific field parameters" src="https://github.com/user-attachments/assets/8cb2b3bd-e98a-4360-91fc-6705910e6b17" />

**⚙️ Step 6: Ready to go!**

At this point you just need to: 
- Add the display field of your monthly/quarterly field parameter to **Values** in the HTML Content visual. By default, the display field has the same name as the parameter.
- Add that same display field to a single-select slicer and choose **M** or **Q**.
- (OPTIONAL, ONLY IF YOU IMPLEMENT THE ONE-METRIC KPI CARDS) Create a slicer to switch between measures using the Measure-Selector column [Measure]


If you configured a shared month/quarter selector, use it to control multiple cards. In **Values**, keep each card’s own field parameter.
## Final Considerations and limitations

After completing the six steps, your KPI Cards are ready to be used. 

Please consider this approach is based on heavily coded cards and relies on HTML custom Visual. Before using it in any production environment make sure the code is well understood, to guarantee timely maintainance, if needed.

## Development notes

After defining the code patterns, I used GitHub Copilot in VS Code extensively to extend repetitive code, add detailed comments, and make bulk edits in the `.pbip` files.
