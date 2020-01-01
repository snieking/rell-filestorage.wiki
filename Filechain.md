# Overview
A filehub can contain multiple filechains. A filechain is where the data is actually stored.

## Chromia
A Chromia filechain runs on Chromia and has a high level of persistence. Storing files in a Chromia Filechain is more expensive than to store it in a common filechain.

## Common
A common filechain can be run by anyone with a Chromia wallet, the idea is that it should be as easy as spinning up a docker container, and then applying to join the common filechain pool. Storing files in a common filechain doesn't guarantee the same level of persistence and high availability as the Chromia filechain, but it is cheaper. Higher level of availability can be specified when storing files in the common filechain by specifying replicas.

1. The user hosts and applies their common filechain to join the filehub. In the application, the following is provided: BRID, node URL as well as the source code for it. The user stakes X amount of CHR, which will be returned after the user successfully migrates their filechain. This will help make sure that a filechain doesn't simply dissappear.
2. The filehub administrator checks the filechain and verifies that it behaves correctly. A verification of the BRID is done by compiling the provided source code. The filehub administrator accept or declines the application. If decline, the stake is returned. If accepted, the filechain joins the pool of nodes.
3. The filehub keep tracks of the filechain and keeps track of how much data has been allocated in the filechain.
4. Monthly, retroactively, the owner of the filechain can request their reward for the previous month. The funds will be transferred to the owners wallet account. The filehub keeps track of which periods the owner has collected their reward for, meaning that an owner can wait with collecting their reward indefinitely.

If an owner wants to delete their filechain (or migrate to a fresh one to clean-up data), they have to instruct the filehub to migrate the data to another filechain. If the owner shuts it down without migrating the data, then they will miss out on the last month's payment as well as their stake. This way we can make sure that a common filechain will maintain quite a good level of persistence.

### Hosting reward
A hosting reward is calculated by checking how much space was allocated in your filechain by accounts with active vouchers during the period. This means that it is smart by filechain owners from time to time to migrate their filechain to free up un-paid space in their filechains.

Once a payment has been created, the timestamp is persisted so that the same period isn't billed twice.