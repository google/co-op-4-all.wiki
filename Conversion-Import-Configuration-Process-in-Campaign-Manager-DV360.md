# Conversion Import Configuration Process in Campaign Manager/DV360 

Co-op4All supports integrations for Offline Conversions Import in Campaign Manager/DV360. This can be optional if the co-op campaings only need the reporting part of the solution and do not want to include bidding strategies to optimize towards conversions.

Follow the steps below to configure the Offline Conversions Import functionality in Campaign Manager.

1. Go to your Campaign Manager account and create a new 'User role'

[[https://github.com/google/co-op-4-all/blob/main/images/cm_dv360_oci/1.png]]
   
   1.1 Select a 'Source user role', it can be the 'Agency Admin' role
   
   1.2 Go to the 'Reporting' section and make sure to check the 'Insert offline conversions' and 'Update offline conversions' permissions for the new role.

[[https://github.com/google/co-op-4-all/blob/main/images/cm_dv360_oci/2.png]]
[[https://github.com/google/co-op-4-all/blob/main/images/cm_dv360_oci/3.png]]

2. Create a new 'User profile'

[[https://github.com/google/co-op-4-all/blob/main/images/cm_dv360_oci/4.png]]

   2.1 Assign an email address for the profile. **IMPORTANT**: this user has to be the same user that generated the tokens (access and refresh) in the deployment step.
   
   2.2 Select the 'User role' created in step 1 and click the 'Save' button.

[[https://github.com/google/co-op-4-all/blob/main/images/cm_dv360_oci/5.png]]

3. Create a Floodlight Configuration and Floodlight Activity to send the conversions to.

[[https://github.com/google/co-op-4-all/blob/main/images/cm_dv360_oci/6.png]]
[[https://github.com/google/co-op-4-all/blob/main/images/cm_dv360_oci/7.png]]
[[https://github.com/google/co-op-4-all/blob/main/images/cm_dv360_oci/8.png]]