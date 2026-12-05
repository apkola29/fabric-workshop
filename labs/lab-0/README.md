# Lab 0: Setup

Get a capacity, create a workspace, check your license and download the lab files.

**Time:** 20 minutes

> **Note:** A free trial covers Labs 0 to 4. The data agents in Lab 5 need a **paid** capacity of size F2 or higher.

## 1. Get a capacity

A capacity is the computing power behind your workspace. Use option A unless someone gave you the name of a paid capacity. Then use option B.

### Option A: free trial (60 days)

1. Go to https://app.fabric.microsoft.com and sign in.
1. Select your profile picture at the top right.
1. Select **Start trial**, then **Fabric and Power BI**.

    ![Screenshot of the Start trial menu.](./images/start-trial.png)

1. In the activation window, keep the default region and select **Activate**.

    ![Screenshot of the activation window.](./images/activate-trial.png)

1. When **Successfully upgraded to a free Microsoft Fabric trial** appears, select **OK**.

### Option B: paid capacity

1. Ask the capacity owner for the capacity name and the **Contributor** role on it.
1. Sign out of Fabric and sign in again.

## 2. Create a workspace

A workspace is where everything you build is kept.

1. In the left menu, select **Workspaces**, then **New workspace**.
1. Name it `Workshop-` and your initials, for example `Workshop-AB`. If the name is taken, add a number.
1. Under **Workspace type**, select **Fabric Trial** if you started a trial, or **Fabric** if you use a paid capacity.
1. Under **Details**, select your capacity.
1. Select **Apply**.

    ![Screenshot of the new workspace pane.](./images/new-workspace.png)

> **You should see:** an empty workspace.

## 3. Check your license

1. Select your profile picture at the top right.
1. Read **License type**. **Pro**, **Premium Per User** or a trial with days left is fine.

    ![Screenshot of the license type.](./images/license-type.png)

> **Note:** Lab 4 needs this. The free Fabric license cannot create a semantic model.

## 4. Get the lab files

1. At the top of this repo's GitHub page, select **Code** > **Download ZIP**, then unzip it.
1. You use the files in the `assets` folder of each lab, for example `labs/lab-1/assets`.

> **Tip:** Use the files from the unzipped folder. A CSV that you save from the GitHub web page is a web page, not data.

## If something goes wrong

- **There is no Start trial button.** Trials may be switched off, or you had one before. Ask your administrator, or use a paid capacity.
- **Fabric and Fabric Trial are greyed out.** You have no active capacity. Start a trial, or ask the owner to resume the capacity and add you as Contributor. Then sign out and sign in again.
- **Your capacity is not in the Details list.** A trial capacity shows only under **Fabric Trial**, and a paid one only under **Fabric**.
- **License type says Free.** Start the free trial (it includes a Power BI trial license), or ask your administrator for a Power BI Pro license.
- **Sign-in goes round in circles, or Fabric picks the wrong account.** Sign out of your other accounts, allow pop-ups and third-party cookies for Fabric, or use another browser profile.

**Next:** [Lab 1: Lakehouse](../lab-1/README.md)
