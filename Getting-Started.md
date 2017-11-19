# Requirements
There are two components necessary to use all the features of **elem**.
1. The **elem** repository: https://github.com/fedoraredteam/elem
1. The curation information stored in the **elem-curation** repository: https://github.com/fedoraredteam/elem-curation

The current version of **elem** requires that the curation repository be cloned separately.  The rationale is that because exploit POC's are now included with the curation data, the act of downloading the exploits to a host must be due to a conscious and deliberate act by the user.  For more information as to what information is stored in the curation repo, please see the **elem-curation** README.md.

## Obtain the Curation Data
We recommend cloning the data via git.
```terminal
git clone https://github.com/fedoraredteam/elem-curation.git
```
