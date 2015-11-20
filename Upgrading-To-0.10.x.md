## Upgrade Checklist

1. Job ids now are formatted to preserve FIFO ordering in ZSETs. So if you are upgrading to 10.x some operations on your current job data in Redis MAY be broken. 
Please start with a new fresh database or clean jobs that are not in final state completed/failed.
