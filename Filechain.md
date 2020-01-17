# Overview
A filehub can contain multiple filechains. A filechain is where the data is actually stored.

## Chromia
A Chromia filechain runs on Chromia and has a high level of persistence. Storing files in a Chromia Filechain is more expensive than to store it in a common filechain.

## Community
A community Filechain can be run by anyone with a Chromia wallet, the idea is that it should be as easy as spinning up a docker container, and then applying to join the community Filechain pool. Storing files in a community Filechain doesn't guarantee the same level of persistence and high availability as the Chromia Filechain, but it is cheaper.

1. The user hosts and applies their community Filechain to join the filehub. In the application, the following is provided: BRID, node URL as well as the source code for it. The user deposits X amount of CHR, which will be returned after the user gracefully shutdown their FIlechain by successfully migrating the active data to another Filechain. If a community provider doesn't shut it down gracefully, then the deposit will be lost, this will help make sure that a Filechain doesn't simply disappear.
2. The filehub administrator checks the filechain and verifies that it behaves correctly. A verification of the BRID is done by compiling the provided source code. The filehub administrator accept or declines the application. If decline, the stake is returned. If accepted, the filechain joins the pool of nodes.
3. The Filehub keep tracks of the Filechain and keeps track of how much data has been allocated in the Filechain.
4. Monthly, retroactively, the owner of the filechain can request their reward for the previous month. The funds will be transferred to the owners wallet account. The Filehub keeps track of which periods the owner has collected their reward for, meaning that an owner can wait with collecting their reward indefinitely.

If an owner wants to delete their Filechain (or migrate to a fresh one to clean-up data), they have to instruct the Filehub to migrate the data to another Filechain. If the owner shuts it down without migrating the data, then they will miss out on the last month's payment as well as their deposit. This way we can make sure that a community filechain will maintain quite a good level of availability.

### Hosting reward
A hosting reward is calculated by checking how much space was allocated in your Filechain by accounts with active vouchers during the period. This means that it is smart by Filechain owners from time to time to migrate their Filechain to free up un-paid space in their Filechains.

Once a payment has been created, the timestamp is persisted so that the same period isn't billed twice.