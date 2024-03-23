JMX File link: [Team Saffron Load Testing JMX File](<https://github.com/br-cz/neighbourhood/blob/main/public/load_testing/TeamSaffronLoadTesting.jmx>)

Snapshot of results:

![TestAggregateReport.jpg](<https://github.com/br-cz/neighbourhood/blob/main/public/load_testing/Test Aggregate Report.png>)

![CapacityRequirementTest.png](<https://github.com/br-cz/neighbourhood/blob/main/public/load_testing/Load Testing Capacity Requirement Pass.png>)

The load testing passes as intended. There is one expected failure correlating to a request for the feature Manage Your Account and its user story "As a registered user, I want my account to be secure so that others don't steal my information or identity". This is because the authorization header was revoked, meaning data cannot be acquired unless proper authorization is acquired from AWS.

Further, 4000 requests are seen in the testing capacity requirement screenshot within a minute from 20 users, which means the capacity requirement has been met.
