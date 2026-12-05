# Lab 2: Pipeline

In Lab 1 you uploaded files by hand. A pipeline copies data in for you, and you can run it again any time. You build a pipeline that copies `orders.csv` from this repo on GitHub into your lakehouse.

**Time:** 30 minutes

> **Start here:** open your **Workshop-AB** workspace. You need the `contoso` lakehouse from Lab 1.

## Create the pipeline

1. Select **New item**. In **Filter by keyword**, type `pipeline` and select **Pipeline**.
1. Name it `copy_orders` and select **Create**.
1. Select the **Activities** tab. Under **Move & transform**, select **Copy data**, then **Add copy data activity** (the last item, not **Add copy job activity**).

## Set the source

1. Select the copy activity on the canvas. Below the canvas, select the **Source** tab.
1. Open the **Connection** drop-down and select **Browse all**. Type `http` in the search box and select **Http**.
1. Fill in the form and select **Connect**:
    - **Url**: `https://raw.githubusercontent.com/`
    - **Connection name**: `github`
    - **Authentication kind**: **Anonymous**

    ![Screenshot of the connection form.](./images/connection.png)

1. Back on the **Source** tab, set **Relative URL** to `apkola29/fabric-workshop/main/labs/lab-2/assets/orders.csv`. Do not start with a slash. Leave **File format** as **Binary**.

    ![Screenshot of the Source tab.](./images/source.png)

## Set the destination

1. Select the **Destination** tab. Open the **Connection** drop-down and select **Browse all**.
1. Select **OneLake catalog**, then select your `contoso` lakehouse.
1. Set **Root folder** to **Files**.
1. Under **File path**, leave **Directory** empty and type `orders.csv` in **File name**.

    ![Screenshot of the Destination tab.](./images/destination.png)

## Run it

1. On the **Home** tab, select **Save**, then **Run**.
1. Select an empty spot on the canvas, then open the **Output** tab below it. Wait for **Succeeded**. It takes 20 seconds to a minute.

    ![Screenshot of the pipeline run.](./images/run.png)

1. Open the `contoso` lakehouse. Next to **Files**, select **...**, then **Refresh**.

    ![Screenshot of the four files in Files.](./images/files.png)

> **You should see:** four files in **Files**. `orders.csv` is 746 KB.

## If something goes wrong

- **The run failed with 404.** The Relative URL has a typo. **Test connection** does not catch this: it only checks the server. To see the error, select the small error icon after **Failed** in the **Activity status** column. Open `https://raw.githubusercontent.com/` followed by your Relative URL in a browser: it must show CSV text.
- **The run failed with a network, blocked or 429 (too many requests) error.** Wait a minute and run again. If it keeps failing, your network may block GitHub: upload `labs/lab-2/assets/orders.csv` to **Files** as in Lab 1, and go on to Lab 3.
- **The form has no Connection name box.** A connection for this Url already exists and Fabric selected it. Select **Connect**.
- **`orders.csv` is not in Files.** Refresh **Files**. If it is still missing, check the **Destination** tab: **Root folder** is **Files**, and **File name** says `orders.csv`. An empty **File name** makes Fabric build folders from the web address.
- **The catalog lists `contoso` more than once.** Pick the row whose **Location** is your workspace.

**Next:** [Lab 3: Bronze, silver, gold](../lab-3/README.md)
