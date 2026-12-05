# Fabric workshop

Build a small data platform in Microsoft Fabric, then ask two data agents the same questions and see why their answers differ.

1. Bring files into a **lakehouse**: upload some, copy one with a pipeline.
1. Clean the data in three layers with notebooks: **bronze**, **silver**, **gold**.
1. Add business meaning in a **semantic model**.
1. Ask two **data agents** the same questions.

It takes 3 to 3.5 hours. Start with [Lab 0](labs/lab-0/README.md).

## What you need

- A laptop with Microsoft Edge or Google Chrome. You install nothing.
- A Fabric account (work or school) with a capacity. A free 60-day trial covers Labs 0 to 4. **Lab 5 needs a paid capacity of size F2 or higher**, because Microsoft does not support data agents on a trial.
- A Power BI Pro, Premium Per User or trial license, for Lab 4.
- For Lab 5, your Fabric administrator must allow data agents. See [Data agent tenant settings](https://learn.microsoft.com/fabric/data-science/data-agent-tenant-settings).

## Labs

| Lab | Topic | Time | Files in the lab's `assets` folder |
| --- | --- | --- | --- |
| [Lab 0](labs/lab-0/README.md) | Setup | 20 min | None |
| [Lab 1](labs/lab-1/README.md) | Lakehouse | 20 min | `customers.csv`, `sales.csv`, `returns.csv` |
| [Lab 2](labs/lab-2/README.md) | Pipeline | 30 min | None. Backup: `orders.csv` |
| [Lab 3](labs/lab-3/README.md) | Bronze, silver, gold | 35 min | `bronze`, `silver` and `gold` notebooks |
| [Lab 4](labs/lab-4/README.md) | Semantic model | 40 min | `measures.dax`, `ai-instructions.txt` |
| [Lab 5](labs/lab-5/README.md) | Data agents | 35 min | None |
| [Lab 6](labs/lab-6/README.md) | Wrap-up | 10 min | None |

You run the notebooks as they are. You write no code. Use the names in the labs exactly: the notebooks read files and tables by name.

If you find an issue, reach out to your facilitator or the repo owner.

All companies, people and data are fictional. [MIT license](LICENSE).
