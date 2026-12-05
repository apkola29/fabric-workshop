# Lab 1: Lakehouse

A lakehouse keeps files and tables in one place. You create one and upload three of the four files you work with. The fourth, `orders.csv`, arrives in Lab 2.

**Time:** 20 minutes

> **Start here:** open your **Workshop-AB** workspace.

## Create the lakehouse

1. Select **New item**.
1. In **Filter by keyword**, type `lakehouse` and select the tile named exactly **Lakehouse**.
1. Name it `contoso`. Keep **Lakehouse schemas** ticked: it lets you group tables into layers. Select **Create**.

    ![Screenshot of the New Lakehouse window.](./images/new-lakehouse.png)

> **You should see:** the empty lakehouse, with **Tables** and **Files** in the **Explorer** pane. Ignore **Context** and **SystemContext**.

## Upload the files

1. On the ribbon, select **Get data** > **Upload files**.
1. In the **Upload files** pane, select the file box. In the lab files you downloaded, open `labs/lab-1/assets` and select `customers.csv`, `sales.csv` and `returns.csv` (hold Ctrl, or Cmd on a Mac, and click each file).
1. Select **Upload**.

    ![Screenshot of the Upload files pane.](./images/upload-files.png)

1. Close the pane. In the **Explorer** pane, select **Files**.

    ![Screenshot of the three files in Files.](./images/files.png)

> **You should see:** `customers.csv` (about 217 KB), `sales.csv` (about 683 KB) and `returns.csv` (about 68 KB) in **Files**.

## If something goes wrong

- **Under Tables there is no `dbo`.** Schemas are off, and you cannot switch them on later. Delete the lakehouse (**...** next to it in the workspace, then **Delete**) and create it again with **Lakehouse schemas** ticked. If Fabric says the name is still being deleted, wait a minute or two, close the window and try again.
- **A file is in the wrong place.** The three files must be directly in **Files**. Delete the others and upload again.

**Next:** [Lab 2: Pipeline](../lab-2/README.md)
