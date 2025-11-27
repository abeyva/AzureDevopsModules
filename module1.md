# Azure DevOps - Part 1: Introduction to SDLC and Version Control

## What is DevOps?

DevOps is a combination of **Development** and **Operations** teams coming together to work on a unified platform to achieve a desired goal.

### The Traditional Problem
In the traditional approach, there was a "wall of confusion" between teams:
1.  **Dev:** Writes the code in an Integrated Development Environment (IDE).
2.  **Ops:** Takes a copy of that code and deploys it to the environment.

**Conflict:** This often led to conflicts (e.g., "It works on my machine but not on the server").

---

## Software Development Life Cycle (SDLC) Models

Historically, development models have evolved to solve efficiency problems.

### 1. Waterfall Model (Sequential)
*Also known as the "Traditional Model" (Without DevOps).*

In this model, the process flows strictly downwards, like a waterfall. One step must be completed before the next begins.

**The Workflow:**
1.  **Client Discussion:** Gathering initial ideas.
2.  **Requirements:** Solution Architects define what is needed.
3.  **Authoring SRS:** Creation of the System Requirement Specification document.
4.  **Plan and Design:** Architects create flow charts and system designs.
5.  **Coding:** Developers write the code based on the design.
6.  **Testing:** QA team performs Unit testing, Integration testing, and Functional testing (mostly manual or script-based).
7.  **Deployment & UAT:** Operations deploy the code, and the Client performs User Acceptance Testing (UAT).
8.  **Monitoring and Support:** Ongoing maintenance.

**Drawbacks:**
* **Poor Resource Utilization:** While developers are coding, testers and operations are idle. While testers are testing, developers are idle.
* **Time Consumption:** It takes a long time to deliver the final product because of the sequential nature.

### 2. Agile Model (Parallel Development)
To avoid the drawbacks of Waterfall, the **Agile model** was introduced. This model focuses on iterative and parallel development.

**The Workflow:**
The application is divided into smaller modules.
1.  **Client Discussion**
2.  **Scrum Master Planning**
3.  **Scrum Calls (Daily Standups)**
4.  **Sprints:** A set period (usually 2 to 3 weeks) to complete specific work.

#### Team Capacity Calculation
Capacity is defined before the sprint begins to ensure realistic goals.

*Example Scenario:*
* **Team:** 10 Developers, 8 Testers, 4 Ops.
* **Availability:** Suppose 10 developers perform 1 hour of core development activity each day.
* **Calculation:** * Daily Capacity: 10 devs × 1 hour = 10 hours.
    * Sprint Capacity (10 days): 10 hours/day × 10 days = **100 hours of development capacity**.

*Note: If 2 developers are unavailable for 2 days, the total capacity is adjusted downwards (e.g., to 96 hours).*

#### Agile Example: E-Commerce Application
In Agile, the app is broken down into modules handled in parallel during a Sprint.

| Module | Features | Team Allocation |
| :--- | :--- | :--- |
| **1. Login** | Login page, Auth features | 2 Devs + 2 Testers + 1 Ops |
| **2. Product** | Product listing, details | 2 Devs + 2 Testers + 1 Ops |
| **3. Cart** | Add to cart, modify cart | 2 Devs + 2 Testers + 1 Ops |
| **4. Payment** | Credit card, UPI integration | 2 Devs + 2 Testers + 1 Ops |

**Advantages:**
1.  **Proper Resource Utilization:** Everyone works simultaneously.
2.  **Faster Delivery:** Takes less time to develop usable features.

**Drawbacks:**
* **Manual Deployment:** Even with Agile, the deployment process is often manual, leading to potential delays between releases.

---

## DevOps: Agile + Automation

DevOps introduces **automation** to the Agile method. Everything done in the Agile workflow is targeted for automation.

### Part 1: Source Code Management (SCM)

The first step in DevOps automation is managing the code.

#### The Problem: Version Conflicts
If Developer A writes code, builds it, and deploys it as "Version 1," and the client requests changes:
1.  The developer edits the working copy.
2.  Deploys "Version 2."
3.  **Issue:** If Version 2 fails and we need to go back to Version 1, it is difficult if the original code was overwritten.

**Solution:** Version Control Systems (VCS). This tracks every modification to the code in a special database.

#### Method A: Centralized Version Control (TFVC / SVN)
*Examples: Team Foundation Version Control (TFVC), Subversion (SVN).*

* **Workflow:** Central Repo ↔ Working Copy.
* **Process:** Developers "Check Out" code to work on it and "Check In" to save it.
* **Drawbacks:**
    * Requires a constant connection to the central server.
    * **Single Point of Failure:** If the central server is lost or corrupted, the entire code history is lost.

#### Method B: Distributed Version Control (Git)
*Examples: GitHub, GitLab, Bitbucket, Azure Repos.*

* **Workflow:** Central Repo ↔ **Local Repo** ↔ Working Copy.
* **Process:**
    1.  Developers have a **Local Repo** on their machine.
    2.  Changes are committed to the Local Repo first (can be done offline).
    3.  Once ready, changes are Pushed to the Central Repo.
* **Advantages:**
    * **No Single Point of Failure:** Every developer has a full backup of the code on their local machine.
    * Supports offline work.

**Conclusion:** Modern DevOps primarily uses the **Git method** for version control, hosted on platforms like GitHub, GitLab, or Azure Repos.
