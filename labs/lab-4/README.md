# Lab 4: Semantic model

A semantic model sits on top of your gold tables and holds the business meaning: how the tables connect, how each number is calculated, and what each name means. You create one, connect its five tables with four relationships, add eight measures, describe five columns and add one AI instruction.

**Time:** 40 minutes

> **Start here:** open your **Workshop-AB** workspace. You need the five gold tables from Lab 3 and a Power BI Pro, Premium Per User or trial license.

## Create the model

1. Open the `contoso` lakehouse. At the top right, select **Analyze data with**, then **SQL analytics endpoint** (a read-only SQL view of the same tables); it can take a minute to open.
1. On the **Home** tab, select **New semantic model**.
1. Name it `sales_model` and leave **Storage mode** as it is. Scroll down to the **gold** schema, the last one, and tick it, which ticks its five tables. Select **Confirm**.

    ![Screenshot of the New semantic model window.](./images/new-model.png)

> **You should see:** nothing opens. After about 30 seconds `sales_model` appears in your workspace.

## Connect the tables

A relationship tells the model how two tables connect. **From** is the table with many rows for each key.

1. In your workspace, select `sales_model`. The model view opens.
1. At the top right, the button says **Viewing**. Select it and choose **Editing**.

    ![Screenshot of the Editing mode.](./images/editing.png)

1. On the **Home** ribbon, select **Manage relationships**, then **+ New relationship**.
1. Make the first relationship in the table below: select the **From** table and click its column, then select the **To** table and click its column. Wait for the options to fill in, and scroll down if the window is cut off.

    | From (many) | To (one) |
    | --- | --- |
    | `orders` . `customer_id` | `customers` . `customer_id` |
    | `orders` . `order_date_key` | `dates` . `date_key` |
    | `sales` . `order_id` | `orders` . `order_id` |
    | `returns` . `order_line_id` | `sales` . `order_line_id` |

1. Check that **Cardinality** is **Many to one (\*:1)** and **Cross-filter direction** is **Single**, and tick **Assume referential integrity**. For the returns row Fabric may show **One to many (1:\*)**: change it.

    ![Screenshot of a relationship.](./images/relationship.png)

1. Select **Save**. Make the other three the same way (**+ New relationship** each time), then select **Close**.

    ![Screenshot of the four relationships.](./images/relationships.png)

> **You should see:** four lines in the diagram, each with its `*` end on the **From** table. If cards hide the lines, drag the cards apart.

## Add the measures

A measure is a named calculation. The script adds eight, such as net revenue and active customers, written in DAX, the formula language of semantic models.

1. In your workspace, select **...** next to `sales_model`, then **Open in DAX query view**.
1. **Query 1** holds a sample query. Select all of it. In the lab files, open `labs/lab-4/assets/measures.dax` with a text editor such as Notepad (right-click, **Open with**), copy all of it and paste it over the sample.
1. Select **Run**.

    ![Screenshot of the DAX query result.](./images/dax-result.png)

1. Select **Update model with changes (8)**, then **Update model**.

> **You should see:** one row per fiscal year, with Net Revenue 1642429.99 for 2025 and 2108334.48 for 2026, and eight measures in the **Data** pane, inside `sales`, `orders` and `returns`.

## Describe five columns

AI reads names and descriptions literally, so you write down what matters.

1. Select `sales_model` in your workspace. If it opens in another view, select **Model view** (bottom left). If the top right button says **Viewing**, switch it to **Editing**.
1. In the **Data** pane, select a column. In the **Properties** pane, type its text in **Description**, then click outside the box.

    | Column | Description |
    | --- | --- |
    | `customers` . `loyalty_tier` | `Loyalty tier, lowest to highest: Explorer, Trekker, Summit, Trailblazer. VIP customers are Trailblazer.` |
    | `customers` . `account_status` | `Whether the online account is enabled. It does not say whether the customer buys. Use the Active Customers measure for that.` |
    | `orders` . `order_status` | `Completed = shipped. Cancelled = cancelled before shipping. Open = placed in the last days, not shipped yet. Only Completed orders count as revenue.` |
    | `orders` . `shipped_date` | `Date the order left the warehouse. Empty for Cancelled and Open orders. An order is late when this is later than promised_ship_date.` |
    | `dates` . `fiscal_year` | `Fiscal year, named for the year it ends. FY2026 = 1 Feb 2025 to 31 Jan 2026. Use fiscal_year, not calendar_year, for fiscal questions.` |

    ![Screenshot of a column description.](./images/description.png)

## Add an instruction

Only Lab 5 uses this, and Lab 5 needs a paid capacity: on a trial, skip this section.

The model has no measure for *on time*, so an agent has to guess which orders count. An instruction is the quick way to tell it; a measure would be better.

1. In the model view, on the **Home** ribbon, select **Prep data for AI**. If your window is narrow, select **Copilot** first.
1. In the list on the left, select **Add AI instructions**. Open `labs/lab-4/assets/ai-instructions.txt` in your text editor, copy all of it and paste it in.
1. Select **Apply**, then **Close**, and wait for **Applying changes** to end.

    ![Screenshot of the AI instructions.](./images/prep-data-for-ai.png)

> **You should see:** the text still in the box when you open **Prep data for AI** again.

Agents treat instructions as hints and can take about six minutes to pick one up. You will see the effect in Lab 5, question 5.

## If something goes wrong

- **The table list is empty, or Fabric says "We can't access the source Delta table".** Check that `gold` ended with `PASS`. On the **Home** ribbon of the SQL analytics endpoint, select **Sync metadata from the Lakehouse**, wait a minute and try again.
- **Fabric says you need a license.** See step 3 of Lab 0.
- **Open in DAX query view is missing.** You need **Write** permission on the model.
- **The result is blank or a value differs.** A relationship is missing, points the wrong way, or has the wrong cardinality. In **Manage relationships**, select **Edit** on each one and check the options.
- **Prep data for AI is greyed out.** If it says "Disabled in viewing mode", switch to **Editing**. Otherwise select **...** next to `sales_model`, then **Settings** > **Q&A**, and switch **Allow people to use Q&A to ask natural language questions about this semantic model** to **On**.

**Next:** [Lab 5: Data agents](../lab-5/README.md)
