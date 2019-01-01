We are currently testing the [rileylink_ios omnipod branch](https://github.com/ps2/rileylink_ios/tree/omnipod-testing) integrated with a private branch of Loop with a small test group. We do get reports of full 3 day usages, but we still have Pod failures.

### Status
To see all fixes done currently, check the commits of the omnipod-testing branch:
https://github.com/ps2/rileylink_ios/commits/omnipod-testing

### Current Faults
80% of all fault codes meaning have been identified and described [here](https://github.com/ps2/rileylink_ios/blob/omnipod-testing/OmniKit/Model/FaultEventCode.swift) but not all codes are clear what causes it. We still have many faults happening after 1 hour till 3 days with these numbers: $67,$68,$6a

### Guidelines for testers:

1. Generate issue reports
   Save the issue report before replacing the Pod, faulty or not.
   Any report is useful, the more the better we can see similarities. You can save them directly from your phone to dropbox, one drive or google drive and post the link to that file or folder, then no PC is needed.
2. Share the logs to the developers and other testers.
   That way we can compare errors. Add the link or file to a message into the relevant fault or succes topic or create a new topic if the fault is not present, like: $6a Event Failures.