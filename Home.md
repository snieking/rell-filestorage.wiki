# Rell File Storage Wiki

Welcome to the Wiki for file storage on the Chromia blockchain.

## Introduction
The idea is to provide a s3-like service dapp. Other dapps can connect to the dapp-chain to store and retrieve files.

The storage solution will include two different types of dapps, a Filechain which stores chunks of files and ensures the integrity of the data. The second type is a Filehub which is connected to FT3 and will verify that the user is allowed to perform operations. The Filehub contains the logic of separating data and also has the responsibility of billing.

A file hub can contain multiple Filechains.

Filechains can be hosted on Chromia and owned by Chromia, but it can also be hosted and managed by users. The user hosting the Filechain will then earn tokens for providing storage.