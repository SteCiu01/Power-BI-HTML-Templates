# HTML Waterfall Visual

Interactive IBCS-style waterfall chart for Power BI built entirely in DAX as an HTML measure. Displays year-over-year variance breakdown by quarter or month (switchable via button), with hover tooltips, color-coded positive/negative bars, and dynamic K/M/B formatting. Supports dual-metric toggling (Revenue vs. Quantity) through a slicer-connected measure selector. 

<img width="45%" alt="Quarterly sales variance waterfall" src="https://github.com/user-attachments/assets/bb815544-b06e-467f-93f8-58ce290dff8d" /> <img width="45%" alt="Monthly sales variance waterfall" src="https://github.com/user-attachments/assets/8ae21932-62d0-40cb-ae25-7f1c34802c7e" />



## How to use it

**⚙️ Step 1: Download the template**

[📥 Download Here](https://github.com/SteCiu01/Power-BI-HTML-Templates/raw/refs/heads/main/HTML-Waterfall-Visual/HTML%20Waterfall%20Visual%20Template.pbix)

**⚙️ Step 2: Create the metric selector table**

This is a necessary step for you being able to switch between metrics to display in the visual (e.g., switch between Total Sales ($) and Quantity Sold)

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

**⚙️ Step 3: Create the `[Actual]` and `[SPLY]` measures**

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

**⚙️ Step 5: Create the field parameter for the monthly and quarterly views**

In Power BI Desktop, select **Modeling → New parameter → Fields** and choose the monthly and quarterly HTML measures. [Microsoft Learn: Field parameters](https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-field-parameters).

There should be a field parameter for the waterfall visual so that you can switch between monthly and quarterly views. See below example:

```
Waterfall Visual Switcher Q-M = {
    ("M", NAMEOF('MeasuresTable'[HTML Waterfall Chart Monthly Visual]), 1),
    ("Q", NAMEOF('MeasuresTable'[HTML Waterfall Chart Quarterly Visual]), 0)
}
```

**⚙️ Step 6: Ready to go!**

At this point you just need to: 
- Add the display field of your monthly/quarterly field parameter to **Values** in the HTML Content visual. By default, the display field has the same name as the parameter.
- Add that same display field to a single-select slicer and choose **M** or **Q**.
- Create a slicer to switch between measures using the Measure-Selector column [Measure]

## Final Considerations and limitations

After completing the six steps, your Waterfall Visual is ready to be used. 

Please consider this approach is based on a heavily visual and relies on HTML custom Visual. Before using it in any production environment make sure the code is well understood, to guarantee timely maintainance, if needed.

## Development notes

After defining the code patterns, I used GitHub Copilot in VS Code extensively to extend repetitive code, add detailed comments, and make bulk edits in the `.pbip` files.
