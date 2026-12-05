# Lab 3: Bronze, silver, gold

You run three notebooks. A notebook is a document of code cells that Spark, the engine in Fabric, runs for you. Each notebook builds one layer of your data, and each layer is a schema in your lakehouse.

| Layer | What it holds |
| --- | --- |
| **bronze** | The four files as tables, exactly as they arrived |
| **silver** | The same data cleaned: duplicates gone, codes turned into words, types fixed |
| **gold** | Tables shaped for questions: `customers`, `orders`, `sales`, `returns` and `dates` |

**Time:** 35 minutes

> **Start here:** open your **Workshop-AB** workspace. **Files** in the `contoso` lakehouse must hold the four files from Labs 1 and 2.

## Import the notebooks

1. In your workspace, select **Import** > **Notebook** > **From this computer**.
1. In the lab files, open `labs/lab-3/assets`. Select `bronze.ipynb`, `silver.ipynb` and `gold.ipynb`, then select **Upload**.

    ![Screenshot of the three notebooks in the workspace.](./images/notebooks.png)

## Run bronze

1. Open the `bronze` notebook. If a **What's new** window opens, select **Skip for now**.
1. In the **Explorer** pane, select **Add data items** > **From OneLake catalog**. Tick your `contoso` lakehouse (its **Location** is your workspace) and select **Add**.

    ![Screenshot of the OneLake catalog.](./images/attach.png)

1. On the **Home** tab, select **Run all**. The first cell can take a minute or two while Spark starts.
1. When the last cell has finished, find the **Check** heading a few cells up.

    ![Screenshot of the PASS line.](./images/bronze-pass.png)

1. Select **Stop session** (the red square on the **Home** tab).

> **You should see:** `PASS: 4 bronze tables`. Below it, small tables show five kinds of mess in the raw data: codes, duplicates, mixed formats, stray spaces and rows that cannot be right.

## Run silver

Do the same with the `silver` notebook: open it, attach `contoso`, select **Run all**, and select **Stop session** at the end.

> **You should see:** `PASS: 4 silver tables` at the end.

## Run gold

Do the same with the `gold` notebook.

> **You should see:** `PASS: 5 gold tables` at the end.

## Check the tables

1. Open the `contoso` lakehouse. Next to **Tables**, select **...**, then **Refresh**.
1. Expand **bronze**, **silver** and **gold**.

    ![Screenshot of bronze, gold and silver expanded in Explorer.](./images/gold-tables.png)

> **You should see:** 4 tables in `bronze`, 4 in `silver` and 5 in `gold`.

## If something goes wrong

- **The notebook says "No default context found" or "Cannot read Files/...".** The lakehouse is not attached, or a file is missing. Do the attach step again. If a file is missing, go back to Lab 1 or Lab 2.
- **A check fails and shows a row count.** A file is wrong or an earlier notebook did not finish. Upload the file again with **Overwrite if files already exist** ticked, then run `bronze`, `silver` and `gold` again, in that order.
- **Nothing happens when you select Run all.** Select it again.
- **The first cell runs for more than five minutes.** Select **Stop session** and run it again.
- **HTTP 430 or `TooManyRequestsForCapacity`.** Stop your other sessions, wait a minute, and run again.

**Next:** [Lab 4: Semantic model](../lab-4/README.md)
