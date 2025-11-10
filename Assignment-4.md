Of course! Here's the assignment rewritten as a comprehensive GitHub Wiki guide, perfect for beginners with no prior knowledge.

I'll structure it as a series of linked pages for the wiki. Let's start with the main Home page.

***

## **Home**

**OSYS 1200 - Assignment 4: User and Directory Permissions**
*A Beginner's Step-by-Step Guide*

---

### **🎯 What You're Actually Doing**

Imagine you're the IT manager for a small company, **CompanyInc**. Your job is to set up the file server. You need to make sure:
*   The **Management** team can access their files.
*   The **Sales** team can access their files.
*   The **Marketing** team can access their files.
*   ...and that these teams can't mess with each other's stuff unless you specifically allow it.

You'll learn to do this with two types of "locks":
1.  **NTFS Permissions (The "Local Lock"):** Controls access for someone sitting at the computer.
2.  **Share Permissions (The "Network Lock"):** Controls access for someone connecting over the network from another computer.

When you combine these two "locks," you get the user's **Effective Permissions**—what they can *actually* do.

---

### **📚 Prerequisites & Setup**

Before you start, make sure you have:
*   Your **Windows 11 Virtual Machine (VM)** from the previous assignment up and running.
*   An **external hard drive** with your VM on it.
*   Basic knowledge of how to start your VM and log in.

---

### **📋 The Grand Plan (Task List)**

This assignment is broken down into five main tasks. Follow them in order.

1.  **[Task 1: NTFS Security Structure](https://github.com/your-repo/wiki/Task-1---NTFS-Security-Structure)** - Set up the "Local Locks" on your folders.
2.  **[Task 2: Shared Folders](https://github.com/your-repo/wiki/Task-2---Shared-Folders)** - Set up the "Network Locks" to share folders over the network.
3.  **[Task 3: Permissions Testing](https://github.com/your-repo/wiki/Task-3---Permissions-Testing)** - Test your shares from your main computer.
4.  **[Task 4: Effective Permissions Summary](https://github.com/your-repo/wiki/Task-4---Effective-Permissions-Summary)** - The big finale: figure out what everyone can *actually* do.
5.  **[Task 5: Backup and Submission](https://github.com/your-repo/wiki/Task-5---Backup-and-Submission)** - Back up your work and submit it professionally.

---

### **📝 Professional Documentation (Your Report)**

**This is crucial.** You are not just doing the tasks; you are documenting your work like a professional. You will create **one single Microsoft Word Document**.

| Requirement | What to Do |
| :--- | :--- |
| **Title Page** | Course name, assignment name, your name, date. |
| **Table of Contents** | Use Word's auto-generate feature (References > Table of Contents). |
| **Introduction** | A short paragraph explaining the assignment's purpose. |
| **Section Headings** | Use clear headings for each task (e.g., `## Task 1: NTFS Security`). |
| **Screenshots** | **Every screenshot must have a title/description.** E.g., "Figure 1: Security tab for Management folder." Screenshots must show your VM's name/user. |
| **No Embedded Files** | All scripts/reports (like the ACL report) must be **pasted as text** into the Word doc. |
| **Citations** | If you use any online help, cite it in APA format in a bibliography. |
| **File Format** | **One .docx file.** Do not submit a PDF. |

> **⚠️ Important Academic Note:** Do NOT copy and paste from the internet or use AI to write your report. Use your own words. You must be able to explain your work.

---

**Ready? Let's begin with [Task 1](https://github.com/your-repo/wiki/Task-1---NTFS-Security-Structure).**

***

## **Task 1 - NTFS Security Structure**

**Goal:** Set the "Local Locks" (NTFS Permissions) on the `CompanyInc` folder structure. This controls what users can do when they are logged directly into your VM.

---

### **Step 1: Understand the Company Structure**

We are working with this folder structure on your `E:` drive:
```
E:\
└── CompanyInc\
    ├── Management\
    ├── Marketing\
    │   ├── Ad Campaign\
    │   │   └── Collateral\
    ├── Sales\
    │   └── Quarterly\
    └── BOrca_Files\
```
And we have these security groups (like teams):
*   `Management`
*   `Sales`
*   `Marketing`
*   ...and a user named `BOrca` who is in the `Management` group.

---

### **Step 2: Remove Inheritance & Default Permissions**

First, we need to remove the default, broad permissions so we can set specific ones.

1.  On your VM, open **File Explorer** and navigate to your **E:** drive.
2.  Right-click the **`CompanyInc`** folder and select **Properties**.
3.  Go to the **Security** tab.
4.  Click the **Advanced** button.
5.  Click the **Disable inheritance** button.
6.  A pop-up will appear. Select **"Convert inherited permissions into explicit permissions on this object."**
    *   *What this does: It copies the old rules to this folder so you can edit them directly, instead of just blocking everything.*
7.  Click **Apply** and **OK**.
8.  You are now back in the Security tab. Find the **Users** group in the list, click on it, and then click **Remove**.
9.  Click **OK** to close the properties window.

**📷 Documentation:** Take a screenshot of the Security tab for the `CompanyInc` folder after you've done this. Label it: *"Figure 1: CompanyInc folder permissions after removing inheritance and the Users group."*

---

### **Step 3: Set Folder Permissions (The ACLs)**

Now, we set the specific permissions for each folder according to this table. Follow the instructions carefully.

| Folder Path | Group | Permission to Set | How to Set It |
| :--- | :--- | :--- | :--- |
| **`E:\CompanyInc\Management`** | Management | **Modify** | 1. Right-click folder > **Properties** > **Security** > **Edit** > **Add**. <br>2. Type `Management`, click **Check Names**, click **OK**. <br>3. Select `Management` and check **Modify**. |
| | Sales | **Read & execute** | 1. Click **Add**, type `Sales`, click **Check Names**, click **OK**. <br>2. Select `Sales` and check **Read & execute**. |
| | Marketing | **Read & execute** | 1. Click **Add**, type `Marketing`, click **Check Names**, click **OK**. <br>2. Select `Marketing` and check **Read & execute**. |
| **`E:\CompanyInc\Marketing`** | Management | **Read & execute** + **Write** | Add the group and check both **Read & execute** and **Write**. |
| | Sales | **Read & execute** + **Write** | Add the group and check both **Read & execute** and **Write**. |
| | Marketing | **Modify** | Add the group and check **Modify**. |
| **`E:\CompanyInc\Marketing\Ad Campaign`** | Management | **Read & execute** + **Write** | (Create this folder first). Set permissions as above. |
| | Sales | **Read & execute** | Set this permission. |
| | Marketing | **Modify** | Set this permission. |
| **`E:\CompanyInc\Marketing\Ad Campaign\Collateral`** | *All Groups* | *Inherited from Parent* | **Just create the folder.** Do NOT change permissions. It will automatically get them from the `Ad Campaign` folder. |
| **`E:\CompanyInc\Sales`** | Management | **Write** (keep defaults) | Add the group and check only **Write**. The other boxes (like Read) will be checked but grey, meaning they are inherited and fine. |
| | Sales | **Modify** | Add the group and check **Modify**. |
| | Marketing | **Write** (keep defaults) | Add the group and check only **Write**. |
| **`E:\CompanyInc\Sales\Quarterly`** | Management | **Write** (keep defaults) | (Create this folder first). Set permissions. |
| | Sales | **Modify** | Set this permission. |
| | Marketing | **Read & execute** | Set this permission. |

---

### **Step 4: Create a Special Folder for BOrca**

1.  Inside `E:\CompanyInc`, create a new folder named **`BOrca_Files`**.
2.  Right-click it > **Properties** > **Security** > **Advanced**.
3.  Click **Disable inheritance**.
4.  In the pop-up, this time select **"Remove all inherited permissions."** (This folder is for BOrca only!).
5.  Click **Add**.
6.  Click **Select a principal**, type `BOrca`, click **Check Names**, and click **OK**.
7.  In the "Basic permissions" list, check **Full control**.
8.  In the "Applies to" dropdown, select **"This folder, subfolders and files."**
9.  Click **OK** until all windows are closed.

---

### **Step 5: Generate Your Permission Report**

This creates a text file report of all the permissions you just set, so you and the marker can verify them.

1.  On your VM, create a folder on your **F:** drive called **`Reports`**.
2.  Click the **Start** button, type "PowerShell", right-click **Windows PowerShell** and select **Run as administrator**.
3.  Copy and paste the following command into the blue PowerShell window and press **Enter**:
    ```powershell
    ICACLS E:\CompanyInc\ /T >> F:\Reports\ACLReport.txt
    ```
    *   **Command Breakdown:**
        *   `ICACLS`: The command to show permissions.
        *   `E:\CompanyInc\`: The folder to check.
        *   `/T`: Do it for all subfolders too (recursive).
        *   `>>`: Save the output to a file.
        *   `F:\Reports\ACLReport.txt`: The file to save it to.
4.  Navigate to `F:\Reports` and open the `ACLReport.txt` file.
5.  **📷 Documentation:** Select all the text in the report, copy it, and **paste it directly into your Word document** under the Task 1 section. Do not attach the file. Label it clearly, e.g., "ACL Permission Report Output".

---

### **Step 6: Answer the Questions**

In your Word document, answer these two questions in your own words.

**❓ Question 1:** "Review each of your Folders (including CompanyInc.) and identify if the folder has Inherited or Explicit Permissions."
*   **How to Answer:** Look at your `ACLReport.txt` or the folder properties. A folder with **Explicit** permissions has them listed directly on it. A folder with **Inherited** permissions gets them from its parent folder. For example, the `Collateral` folder should have inherited permissions.

**❓ Question 2:** "What are the Default Permissions assigned to the ROOT of the E drive?"
*   **How to Answer:** Right-click your **E: drive** in File Explorer > **Properties** > **Security** tab. List the groups/users you see there (e.g., `SYSTEM`, `Administrators`, `Users`, etc.) and their general permissions (e.g., Full Control, Read & execute).

---

**➡️ Next: [Task 2 - Shared Folders](https://github.com/your-repo/wiki/Task-2---Shared-Folders)**

***

## **Task 2 - Shared Folders**

**Goal:** Set up the "Network Locks" (Share Permissions) to allow users to access the folders from another computer (your Host PC) over the network.

---

### **⚠️ Important: Share vs. NTFS Permissions**

Remember the two locks?
*   **Share Permission:** The first lock on the network gate.
*   **NTFS Permission:** The second lock on the actual file cabinet inside.

When a user connects over the network, Windows checks **both** permissions and gives the user the **most restrictive** of the two. If the Share permission is "Read" but the NTFS is "Modify", the user only gets "Read".

---

### **Step 1: Configure Share Permissions**

We will use **Advanced Sharing** for each main department folder.

#### **1. Share the `Management` Folder**

1.  On your VM, right-click `E:\CompanyInc\Management` > **Properties**.
2.  Go to the **Sharing** tab.
3.  Click **Advanced Sharing...**.
4.  Check the box for **Share this folder**.
5.  In the "Share name" field, type: **`Management$`**
    *   *The `$` on the end makes it a **hidden share**. It won't show up if someone just browses the network, but you can connect to it directly if you know the name.*
6.  Click the **Permissions** button.
7.  In the permissions window, you'll see the **Everyone** group is given "Read" by default. Select **Everyone** and click **Remove**.
8.  Now, click **Add**.
    *   Type `Management`, click **Check Names**, then **OK**.
    *   With `Management` selected, check the box for **Full Control**.
9.  Click **Add** again.
    *   Type `Sales`, click **Check Names**, then **OK**.
    *   With `Sales` selected, check the box for **Read**.
10. Click **Add** again.
    *   Type `Marketing`, click **Check Names**, then **OK**.
    *   With `Marketing` selected, check the box for **Read**.
11. Click **OK**, then **OK** again, then **Close**.

**📷 Documentation:** You need **3 screenshots** for this folder, one for each group's share permissions.
*   Go back to **Advanced Sharing > Permissions**.
*   Select the `Management` group and take a screenshot. Label it: *"Figure 2a: Management$ Share Permissions for Management Group (Full Control)."*
*   Select the `Sales` group and take a screenshot. Label it: *"Figure 2b: Management$ Share Permissions for Sales Group (Read)."*
*   Select the `Marketing` group and take a screenshot. Label it: *"Figure 2c: Management$ Share Permissions for Marketing Group (Read)."*

#### **2. Share the `Marketing` Folder**

Repeat the process for `E:\CompanyInc\Marketing`:

*   **Share name:** `Marketing$`
*   **Permissions:**
    *   `Management` group: **Full Control**
    *   `Marketing` group: **Change**
    *   `Sales` group: **Read**
    *   **Remove** the 'Everyone' group.

**📷 Documentation:** Take the same 3 screenshots for this share, clearly labeled.

#### **3. Share the `Sales` Folder**

Repeat the process for `E:\CompanyInc\Sales`:

*   **Share name:** `Sales$`
*   **Permissions:**
    *   `Management` group: **Full Control**
    *   `Marketing` group: **Read**
    *   `Sales` group: **Change**
    *   **Remove** the 'Everyone' group.

**📷 Documentation:** Take the same 3 screenshots for this share, clearly labeled.

**You should now have 9 screenshots in total for this task.**

---

### **Step 2: Verify Shares in MMC**

1.  On your VM, open your **Custom Console1** MMC that you created in a previous assignment.
2.  If you don't have the **Shared Folders** snap-in added for the **Local Computer**, add it now (File > Add/Remove Snap-in...).
3.  In your console, navigate to **Shared Folders > Shares**.
4.  You should see your three new shares listed: `Management$`, `Marketing$`, and `Sales$`.

**📷 Documentation:** Take a screenshot of the MMC console showing these three shares. Label it: *"Figure 3: Shared Folders MMC snap-in view showing all created shares."*

---

**➡️ Next: [Task 3 - Permissions Testing](https://github.com/your-repo/wiki/Task-3---Permissions-Testing)**

***

## **Task 3 - Permissions Testing**

**Goal:** Test your setup by connecting to the shared folders from your main computer (the Host PC) to make sure everything works as expected.

---

### **Step 1: Find Your VM's Network Name**

1.  On your **VM**, right-click the **Start** button and select **System**.
2.  Look for the **"Device name"**. (e.g., `WIN11-VM`, `DESKTOP-ABC123`).
3.  Write this name down. You will need it to connect.

---

### **Step 2: Connect from Your Host PC**

1.  On your **real computer (the Host PC)**, open **File Explorer**.
2.  Click on the **address bar** at the top (where it says "This PC > ...").
3.  Type the following, using your VM's name, and press **Enter**:
    ```
    \\[Your-VM-Name]\Management$
    ```
    *   **Example:** If your VM name is `WIN11-VM`, you would type: `\\WIN11-VM\Management$`

4.  A Windows Security login window will appear.
5.  You need to log in with the credentials of a user on the **VM**.
    *   **Username:** `[Your-VM-Name]\BOrca` (e.g., `WIN11-VM\BOrca`)
    *   **Password:** (The password you set for the BOrca account on your VM)
6.  Click **OK**.

> **💡 Tip:** If you get an error, check:
> *   Are both the Host PC and VM on the same network? (e.g., both connected to the same Wi-Fi).
> *   Did you type the share name correctly, including the `$`?
> *   Are your VM's firewall settings blocking the connection? (You might need to set the network profile to "Private" on the VM).

---

### **Step 3: Test BOrca's Permissions**

Since BOrca is in the `Management` group, he should have extensive permissions in the `Management$` share.

1.  Once connected, try to **create a new text file** in the share (Right-click > New > Text Document).
2.  Try to **delete** a file (if there is one to delete).
3.  **Record your results** in your Word document.
    *   *Example: "Successfully connected to the \\WIN11-VM\Management$ share as BOrca. Was able to create, modify, and delete files, confirming effective permissions of at least 'Modify'."*

---

### **Step 4: Check Your MMC Console**

1.  Back on your **VM**, open your **Custom Console** with the **Shared Folders** snap-in.
2.  Now look at the other sections under Shared Folders:
    *   **Sessions:** Shows who is currently connected to your shares. You should see your Host PC's name connected as `BOrca`.
    *   **Open Files:** Shows which files are currently being used by network users.

**📷 Documentation:** Take a screenshot of the **Sessions** and **Open Files** nodes while you are connected from your Host PC. Label it: *"Figure 4: Shared Folders MMC showing an active session and open files from the host connection."*

---

**➡️ Next: [Task 4 - Effective Permissions Summary](https://github.com/your-repo/wiki/Task-4---Effective-Permissions-Summary)**

***

## **Task 4 - Effective Permissions Summary**

**Goal:** This is the core analysis of the assignment. You will determine the final, actual permissions for each group on each folder by combining the NTFS and Share permissions.

---

### **📊 The Golden Rule of Effective Permissions**

When combining Share and NTFS permissions, the **most restrictive** permission wins.

**Examples:**

| Share Permission | NTFS Permission | **Effective Permission** |
| :--- | :--- | :--- |
| Read | Modify | **Read** |
| Full Control | Read & Execute | **Read & Execute** |
| Change | Modify | **Modify** (They are essentially the same) |
| Read | Full Control | **Read** |

---

### **🛠️ How to Complete the Table**

1.  Download the Excel file (`EffectivePermissionsSummaryTablev10.23.25.xlsx`) from BrightSpace.
2.  The spreadsheet will have rows for each folder and columns for each group.
3.  For each cell, you need to write down the **Effective Permission**.

**Process for each cell:**
1.  **Recall the Share Permission** you set in Task 2 for that group and folder.
2.  **Recall the NTFS Permission** you set in Task 1 for that group and folder.
3.  **Compare them.** Which one is *more restrictive*?
4.  **Write the abbreviation** for the most restrictive permission in the cell.
    *   **F** = Full Control
    *   **M** = Modify
    *   **RX** = Read & Execute
    *   **R** = Read
    *   **W** = Write (This is a special case, often combined with RX)
    *   **NA** = No Access / Not Applicable (If the group has no permissions at all)

**Walkthrough Example: Sales Group on the `Management` Folder**
1.  **Share Permission:** From Task 2, the `Sales` group has **Read** on `Management$`.
2.  **NTFS Permission:** From Task 1, the `Sales` group has **Read & Execute** on `E:\CompanyInc\Management`.
3.  **Comparison:** Read is more restrictive than Read & Execute.
4.  **Effective Permission:** **R** (for Read).

---

### **💾 Saving and Submitting the Table**

This is submitted **separately** from your main Word document.

1.  Once you have filled in the entire table in Excel, go to **File > Save As**.
2.  Choose the location where you want to save it.
3.  In the **"Save as type"** dropdown menu, **you must select "CSV (Comma delimited) (*.csv)"**.
4.  Click **Save**. You may get a warning about features not being compatible with CSV. Click **Yes**.
5.  **Upload this .csv file** to the Assignment 4 dropbox on BrightSpace.

> **🚨 CRITICAL WARNING:** If you submit the table in the wrong format (like .xlsx inside the Word doc) or don't submit it separately as a .csv, you will lose a very significant number of marks.

---

**➡️ Next: [Task 5 - Backup and Submission](https://github.com/your-repo/wiki/Task-5---Backup-and-Submission)**

***

## **Task 5 - Backup and Submission**

**Goal:** Preserve your work by creating a backup and finalize your professional documentation for submission.

---

### **Step 1: Create a VM Snapshot**

A snapshot saves the exact state of your VM at this moment, allowing you to return to it instantly if something goes wrong later.

1.  Make sure your VM is in a clean state (you can shut it down).
2.  In your virtualization software (VMware Workstation or VirtualBox), find the snapshot manager.
    *   **VMware:** VM > Snapshot > Take Snapshot...
    *   **VirtualBox:** Machine > Take Snapshot...
3.  Name the snapshot: **`PostA4`**
4.  Add a description if you like (e.g., "State of VM after completing Assignment 4").
5.  Click **OK** to take the snapshot.

**📷 Documentation:** Take a screenshot of your snapshot manager showing the new `PostA4` snapshot. Label it: *"Figure 5: Snapshot manager showing the PostA4 snapshot."*

---

### **Step 2: Create a "Gold Copy" Backup**

A snapshot is inside your VM software. A "Gold Copy" is a full, manual backup of the entire VM folder that you store in a different location.

1.  **Shut down** your virtual machine completely.
2.  Using File Explorer on your **Host PC**, navigate to the folder where your VM files are stored (this is likely on your external hard drive).
3.  Find the main folder for your **OSYS1200 VM**. It will contain `.vmdk`, `.vmx`, `.nvram` files (for VMware) or `.vdi`, `.vbox` files (for VirtualBox).
4.  **Copy** this entire folder.
5.  **Paste** it to a safe location **other than your portable drive**. (e.g., your laptop's internal hard drive, a cloud storage service, or a second USB drive).
6.  This is your "Gold Copy" backup.

**📷 Documentation:** This screenshot is very specific. You must show:
*   The **name** of the Gold Copy folder.
*   Its **location** (visible in the File Explorer address bar).
*   The **contents** of the folder (the VM files).
*   The **date modified**.

Navigate to the folder containing your Gold Copy. Arrange the window so all four pieces of information are visible. Take a screenshot. Label it: *"Figure 6: Properties of the Gold Copy backup folder, showing name, location, contents, and date."*

---

### **Step 3: Finalize Your Professional Document**

Go through your Word document one last time. Use this checklist:

- [ ] **Title Page** is complete.
- [ ] **Table of Contents** is updated (right-click it > Update Field > Update entire table).
- [ ] **Introduction** is written.
- [ ] **All Task Sections** are present and clearly labeled.
- [ ] **All Screenshots (9+)** are included, in order, with descriptive titles.
- [ ] **ACL Report** is pasted as text into the document.
- [ ] **Task 1 Questions** are answered in my own words.
- [ ] **Bibliography** is included if I used any external sources.
- [ ] The file is saved as a **.docx** file.

---

### **Step 4: Submit Everything to BrightSpace**

You will submit **two files**:

1.  **Your Professional Report:** The single, comprehensive Word document (`.docx`).
2.  **Your Effective Permissions Table:** The separate spreadsheet file (`.csv`).

Upload both files to the **Assignment 4 dropbox** on BrightSpace.

---

### **✅ You have now completed Assignment 4!**