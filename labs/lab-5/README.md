# Lab 5: Data agents

A data agent answers questions about your data in plain English. It turns each question into a query, runs it and shows the answer. You build two agents and ask both the same questions. `gold_agent` reads the gold tables. `model_agent` reads your semantic model.

**Time:** 35 minutes

> **Start here:** open your **Workshop-AB** workspace. You need `sales_model` from Lab 4 and a **paid** capacity of size F2 or higher: a trial cannot create data agents. On a trial, read the lab and go on to Lab 6.

## The questions

Ask each question exactly as written, in a new chat each time. Write down each answer and the table or measure the query used.

**Question 1**

```text
What was our net revenue in fiscal year 2026?
```

**Question 2**

```text
How many VIP customers do we have in total, and what share of fiscal 2026 net revenue did they generate?
```

**Question 3**

```text
What percentage of the orders placed in Q4 of fiscal year 2026 shipped late?
```

**Question 4**

```text
Show net revenue by fiscal quarter for fiscal year 2026.
```

**Question 5**

```text
What share of the orders placed in fiscal year 2026 were on time?
```

## Create gold_agent

1. In your workspace, select **New item**. In **Filter by keyword**, type `data agent` and select **Data agent** (not **Operations agent**).
1. Name it `gold_agent` and select **Create**. If a **Welcome to data agent** window opens, select **Skip for now**.
1. Select **Add a data source**. In the window, open **Explorer** on the left, select your workspace, select `contoso` (its type is **Lakehouse**), then **Add**.
1. In the **Explorer** pane, tick `gold` (under `contoso` and **Schemas**), which ticks its five tables.

    ![Screenshot of the gold tables ticked.](./images/gold-agent-tables.png)

> **You should see:** five ticked tables under **gold**. The pane is narrow and cuts the names short, so count them.

## Ask gold_agent

1. Paste question 1 into the chat box and send it. The answer takes 10 to 30 seconds.
1. Under the answer, select **1 step completed**, then the row that starts with **Analyzed**. The **SQL** box shows the query the agent wrote. If it is hidden, select **Show input**.

    ![Screenshot of an answer with its SQL.](./images/gold-agent-answer.png)

1. Write down the answer, and one thing the SQL assumed, for example which orders it counted.
1. Select **Clear chat** and confirm it. Ask the next question.

## Create model_agent

1. Create a second data agent named `model_agent`, as above.
1. Select **Add a data source**. In the window, open **Explorer** on the left, select your workspace, select `sales_model` (its type is **Semantic model**), then **Add**.
1. In the **Explorer** pane, tick `sales_model`, which ticks its five tables. If a window says **Standard runtime supports up to 25 tables**, select **Continue with Standard**.

    ![Screenshot of the sales_model tables ticked.](./images/model-agent-tables.png)

## Ask model_agent

1. Ask the same five questions, in a new chat each time. This time the **Analyzed** row shows DAX. Look for your measures, such as `[Net Revenue]` and `[Late Order %]`.

    ![Screenshot of an answer with its DAX.](./images/model-agent-answer.png)

1. Write down the answers.

## Compare

| Question | Correct answer |
| --- | --- |
| 1 | 2,108,334.48 |
| 2 | 166 VIP customers, 434,575.84, which is 20.6% |
| 3 | 17.0% |
| 4 | Q1 370,242.64, Q2 655,530.84, Q3 485,844.03, Q4 596,716.97 |
| 5 | About 88.3% |

> **You should see:** `model_agent` matches these answers. `gold_agent` usually does not: it counts cancelled orders, ignores refunds, and guesses what VIP, Q4 and on time mean. Agents vary from run to run, so judge the query, not the wording.

Question 5 tests the instruction from Lab 4: look for `1 - [Late Order %]` in the DAX. Without it, agents divide by all orders and answer 81.7%. If you got 81.7%, wait a few minutes and ask again in a new chat.

**Instructions are hints, not rules.** Put meaning in the model first, use instructions for what the model cannot say yet, and ask again after every change.

## If something goes wrong

- **Create fails with "Can't create data agent in this workspace", or there is no Data agent tile.** On a trial capacity, data agents are not available. Otherwise your administrator may not have allowed them.
- **An agent stays on "Power BI loading".** Reload the page. If that does not help, open Fabric in a new browser tab and open the agent again.
- **Question 5 still gives 81.7% after ten minutes.** Open **Prep data for AI** (Lab 4) and check that the text is saved. Instructions typed into the agent itself (**Agent instructions**) do not apply to a semantic model.
- **An answer says "I wasn't able to retrieve any data".** Ask the question again in a new chat.

**Next:** [Lab 6: Wrap-up](../lab-6/README.md)
