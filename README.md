# Warehouse Design and Cost Control

A hands-on lab on Snowflake's elastic compute — choosing the right warehouse type, sizing it deliberately, and configuring the cost controls that let you hand real compute to a team.

## Format

A self-paced, hands-on lab (about an hour). Work through the sections in order in your own Snowflake account.

## Sections

| # | Section | What you'll cover | Hands-On |
|---|---------|-------------------|----------|
| 1 | How Snowflake Compute and Cost Work | Per-second billing and the 60-second minimum, suspended-means-zero, separated storage and compute, where to see every credit | Concept |
| 2 | Choosing a Warehouse Type | Standard (and the `GENERATION` clause for Gen2), Snowpark-optimized, Adaptive, Interactive, plus multi-cluster as a configuration on top of a type | Yes |
| 3 | Sizing Strategy | Scale up vs. scale out, multi-cluster `MIN`/`MAX`, `SCALING_POLICY`, and what a cluster ceiling does and does not cost | Yes |
| 4 | Auto-Suspend / Auto-Resume | Idle-time tuning, the cache trade-off, statement timeouts | Yes |
| 5 | Resource Monitors | Account + per-warehouse monitors, escalating triggers (`NOTIFY` → `SUSPEND` → `SUSPEND_IMMEDIATE`) | Yes |
| 6 | Budgets | `SNOWFLAKE.CORE.BUDGET`, account vs. custom budgets, forecasting, email notifications, optional per-user quota | Yes |

## Cost Mechanics Worth Knowing First

Two mechanics are easy to get subtly wrong, and both change how you'd tune a warehouse:

- **Per-second billing has a 60-second floor, and the floor restarts on every resume.** So an over-aggressive `AUTO_SUSPEND` on bursty work can cost *more* than a relaxed one — the trade-off Section 4 walks through.
- **A high cluster ceiling is a ceiling only in Auto-scale mode** (`MIN_CLUSTER_COUNT` < `MAX_CLUSTER_COUNT`), where you're billed for the clusters that actually run. In Maximized mode (`MIN` = `MAX`), Snowflake starts every cluster with the warehouse.

## Prerequisites

- A Snowflake account (trial, sandbox, or dev) where you can use the `ACCOUNTADMIN` role
- **Enterprise Edition or higher.** Multi-cluster warehouses (Section 3) and Adaptive Warehouses (Section 2) are both Enterprise Edition features. A trial works, but only if you selected Enterprise Edition or higher at sign-up — edition is a choice you make when you create the account, not a default you inherit.
- **A verified email address on your user account**, needed for the budget email notifications in Section 6
- **Resource monitor notifications enabled on your profile** if you want Section 5's `NOTIFY` trigger to reach you — they're off by default, and enabling them also requires the verified email above
- A compute pool for the notebook service — the default `SYSTEM_COMPUTE_POOL_CPU` works
- **A query warehouse is needed (XS is fine).** Several cells read `SNOWFLAKE.ACCOUNT_USAGE` — the verified-email lookup in Section 6 and the credits queries at the end — and those need a running warehouse.

No external integrations required; all SQL runs in a clean trial account.

> **Note on Section 2:** every warehouse type the lab creates is Generally Available, though several are GA in selected regions only. The hands-on cells create a standard warehouse and an Adaptive Warehouse. Adaptive requires Enterprise Edition or higher and a supported region, so Section 2 includes a `SELECT CURRENT_REGION()` check. Gen2 is not a separate warehouse type — it's the `GENERATION` clause on a standard warehouse, and whether you get it by default depends on your region and warehouse size. Interactive is covered as reference only: its minimum `AUTO_SUSPEND` is 24 hours and its minimum billable period is 1 hour, which makes it a poor fit for a short lab.

## How to Run This Notebook

This is a **Snowflake Notebook in Workspaces**. You'll download the notebook, upload it into a workspace, create a compute service to run it, then run the cells.

### 1. Download the notebook

Download [`warehouse-design-and-cost-control.ipynb`](warehouse-design-and-cost-control.ipynb) from this repo's GitHub page to your computer.

### 2. Open Workspaces

Sign in to Snowsight. In the left nav under **Work with data**, hover over **Projects** and click **Workspaces**.

### 3. Select your workspace

Click the workspace dropdown at the top-left and select **My Workspace** — make sure it shows the checkmark.

### 4. Upload the notebook

Click **+ Add new**, choose **Upload files**, and select the `.ipynb` you downloaded. It opens in the editor.

<p align="center"><img src="images/01-upload-files.png" alt="Add new, then Upload files" width="402"></p>

### 5. Create the notebook service (compute)

Click the arrow next to the **Connect** button, then **+ Create new service**.

<p align="center"><img src="images/02-create-new-service.png" alt="Connect dropdown showing Create new service" width="700"></p>

In **Connect your notebook**, set the **Service name** to `warehouse_cost_webinar` and click **Create and connect**. The defaults are fine (Container Runtime v2.6, CPU, Python 3.12, `SYSTEM_COMPUTE_POOL_CPU`, 24-hour idle timeout).

<p align="center"><img src="images/03-create-and-connect.png" alt="Connect your notebook dialog" width="548"></p>

While it connects, the **Connect** button is greyed out with a **Connecting** spinner — this usually takes a minute or less.

<p align="center"><img src="images/04-connecting.png" alt="Connecting" width="700"></p>

When it's ready, the button shows a green check and **Connected**.

<p align="center"><img src="images/05-connected.png" alt="Connected" width="596"></p>

### 6. Run the lab

**Select the `ACCOUNTADMIN` role** in the picker (top-left) before you run anything. The cells then step *down* to least-privilege roles (`SYSADMIN`, `SECURITYADMIN`) on their own via `USE ROLE` — but they can only do that if you start on ACCOUNTADMIN. (Starting on a lower role like `SYSADMIN` makes the account-level steps fail with "insufficient privileges.") **Also pick a warehouse** — any size — because a few cells read `SNOWFLAKE.ACCOUNT_USAGE` and need compute. Then:

1. Run the **`setup`** cell first — it creates the working database (`WAREHOUSE_COST_HOL`) and a small utility warehouse.
2. Work through the sections in order — each step is numbered `X.Y` (e.g., Step 2.1, Step 4.2). Run a cell by selecting it and clicking the **▶ Run cell** button. Skip the optional cells if you're timeboxing.
3. At the end, run **Burn a Few Credits**, then **Read Credits Live** — that's the visibility payoff.
4. When you're done, uncomment and run the **cleanup** cell to remove everything the lab created.

> **What a successful run looks like:** each cell turns **green** with a small result table or a "statement executed successfully" message. After the burn step, **Read Credits Live** should show `HOL_DEV_WH` with non-zero credits. The historical `ACCOUNT_USAGE` query may still be sparse — that view carries up to 3 hours of latency, so re-run it later if needed.

<p align="center"><img src="images/06-run-cell.png" alt="Run a cell with the Run cell button" width="700"></p>

> **Re-running:** All SQL cells are idempotent — safe to re-run without errors.

## Object Naming

All lab objects use a `HOL_` prefix (for example `HOL_DEV_WH`, `HOL_ACCOUNT_RM`, `HOL_BI_BUDGET`) so they're easy to spot and won't collide with existing objects in your account. The cleanup cell removes them all.

## Series Context

Part of a multi-part Snowflake admin webinar series. Each lab stands on its own — no required order, and no dependency on objects created in another session.

## License

Licensed under the [Apache License 2.0](LICENSE).

## Disclaimer

This is a teaching artifact, not an officially supported Snowflake product. It creates real warehouses, resource monitors, budgets, and a notification integration in whatever account you point it at, so run it in a trial, sandbox, or dev account — not production. Read each cell before you run it, and run the cleanup cell when you're done.
