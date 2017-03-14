## Introduction
This is arguably the most difficult component of Manticore to program correctly. Not only are the watches for the waiting list being triggered constantly, but this waiting list changes depending on the request list. The waiting list determines whether users actually have an allocation of core/HMI, which means making a bunch of HTTP calls to Nomad to ensure that this happens while managing the waiting list. The algorithm shown below is the best known method of managing a waiting list while ensuring that allocations of core and HMI are being created for the users.

### Files Involved
```
/server/app/watches/shell.js (waitingWatch function)
/server/app/watches/job/shell.js
```

### Algorithm Overview
Each user is assigned one of three states: "waiting", "pending", and "claimed". When Manticore adds users to the waiting list, the starting state is "waiting".

* Waiting: The user needs a core/HMI. The user may need to wait for many users before being considered
* Pending: The user can have a core/HMI. The job is submitted and Manticore waits to ensure the tasks are running
* Claimed: The user has a running core/HMI. 

On a waiting list update...
```
Are there any users in the "pending" state?
    Yes: Watch the allocation status of the job for that user. Wait for both core and HMI allocations
         Both allocations are running: Check-and-set the user to the "claimed" state
         At least one of the allocations failed: Check-and-set the user to the "waiting" state
    No: Find the next user in the waiting list and plan a job submission for that user
        The plan failed: There are not enough resources to run core and HMI. Do nothing
        The plan succeeded: Check-and-set the user to "pending". 
                            If the check-and-set succeeds, submit the job for a core task
```

A check-and-set operation is a Consul HTTP feature where the current state of the KV store is obtained and only allows one client to make a change to that store at a time. If multiple clients get the current state of the KV store and later decide to change the store data, only one of those clients will succeed.

### Waiting for allocations
Manticore can set up watches for allocations from a job using blocking queries on the HTTP API. Manticore will keep watching the allocation status of the job for a user by continuously checking the state of the allocations. Manticore is only interested in two of many possible states: "running" and "failed". When both allocations are "running", then core and HMI are running and Manticore can consider another user for allocations. If either allocation is in the "failed" state, then something uncontrollable happened and the only option is to put the user back into the waiting list for future considerations.

