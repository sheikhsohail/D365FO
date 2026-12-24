# SSH Customer Status Update: multithreaded batch job (D365 F&O)

## What it does
Sets a status on customers (CustTable) across legal entities, in parallel.
The work is split twice: by **company**, then by **batch size** (default 20).

    Menu item -> Controller -> dialog (Contract + UIBuilder)
                     |
                     v
          Service.createTasks (parent batch task)
             |-- USMF: 100 customers -> 5 runtime tasks of 20
             |-- DEMF: 100 customers -> 5 runtime tasks of 20
                     |
                     v
          Service.processCustomers (10 tasks, run in parallel)

USMF and DEMF are example company ids. The count is rounded up per company
(101 and 99 customers give 6 + 5 = 11 tasks).

## Objects
| Object | Purpose |
|---|---|
| SSHMultiThreadedContract | User parameters, defaults, validation |
| SSHMultiThreadedTaskContract | Company and RecId range of one task |
| SSHMultiThreadedUIBuilder | Company multi-select, task count message |
| SSHMultiThreadedController | Entry point, captions, retry |
| SSHMultiThreadedService | Splits the work and updates customers |

## Setup in Visual Studio
1. Create a Dynamics 365 project in your model (it needs references to
   ApplicationPlatform, ApplicationFoundation, ApplicationSuite, Directory).
2. New **Base Enum** `SSHCustProcessStatus`: `NotProcessed` = 0, `Processed` = 1.
3. **CustTable > Create extension**. Add an Enum field `SSHProcessStatus`
   using that enum.
4. Create the five classes and paste in the code from the .xpp files.
5. New **Action menu item** `SSHMultiThreaded`: Object Type = Class,
   Object = `SSHMultiThreadedController`.
6. Add the menu item to a menu extension (for example AccountsReceivable) and
   to a security privilege, then assign the privilege to a duty or role.
7. Build the model and **synchronize the database**.

## Dialog parameters
| Parameter | Default | Notes |
|---|---|---|
| Legal entities | empty = current | Multi-select |
| Batch size | 20 | 1 to 1000. Changing it shows the expected task count |
| New status | Processed | Choose NotProcessed to reset the demo |
| Preview only | No | Lists planned tasks, updates nothing |
| Run in the background | No | **Turn on for multithreading** |

Legal entities are typed or picked as ids separated by `;`.

## Test script
1. Have 100 customers in each of two legal entities.
2. Run with Preview only = Yes. Expect 10 planned tasks.
3. Run with Run in the background = Yes. In **System administration > Batch jobs**,
   check the job and its history: 1 parent task and 10 runtime tasks.
4. Run again. Expect 0 tasks, because nothing is left to update.
5. Reset with New status = NotProcessed.

## Business cases
The demo field stands for any "has this customer been handled?" flag.

| Case | Situation | Why this design helps |
|---|---|---|
| Data migration | Mark imported customers as checked after go-live | Large volume, one-off, restartable |
| Periodic compliance review | Flag customers for a yearly KYC or tax data check | All legal entities in one run |
| Master data cleanup | Classify inactive customers for review | Preview shows the scope first |
| Integration handover | Mark customers as ready to send to a CRM | One failed slice does not stop the rest |
| Policy change | Re-evaluate customers after new credit terms | Nightly batch keeps daytime load low |

For cases like KYC or credit, replace the simple assignment in
`processCustomers` with the real rule.

## Design notes
- **Runtime tasks** are used, so the number of tasks follows the data.
- **One transaction per task.** A failed task rolls back its own 20 records.
  Running the job again picks up only what is left.
- **Parallelism depends on the batch server.** 10 tasks run together only if
  enough batch threads are free.
- **Security:** the user running the batch needs access to every selected company.
- **Retry:** `isRetryable` covers transient SQL connection errors only. It does
  not rerun a task that failed because of a code or data error.
- Very small batch sizes on large tables create many tasks. Start at 500 or more
  for real volumes, and measure.

## Status of this code
Written without access to a D365 environment, so it has **not been compiled or
run**. Build it in a development environment first.
