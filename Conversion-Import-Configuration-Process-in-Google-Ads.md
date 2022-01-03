# Google Ads Conversion Import Configuration Process

Co-op4All supports integrations for Offline Conversions Import in Google Ads. This can be optional if the co-op campaings only need the reporting part of the solution and do not want to include bidding strategies to optimize towards conversions.

Follow the steps below to configure the Offline Conversions Import functionality in Google Ads.

1. Access you Google Ads account and go to the 'Conversions' option in the Measurement section, under the 'Tools & Settings' menu.

[[https://github.com/google/co-op-4-all/blob/main/images/google_ads_oci/1.png]]

2. Click on the 'New Conversion Action' button to create a new 'Conversion Action'.

[[https://github.com/google/co-op-4-all/blob/main/images/google_ads_oci/2.png]]

3. Click on the 'Import' option and then select the 'Other data sources or CRMs' option. Then, click on the 'Track conversions from clicks' option and click 'Continue'.

[[https://github.com/google/co-op-4-all/blob/main/images/google_ads_oci/4.png]]

4. Then, the new page will show the configuration for the new conversion action. 
   
   4.1 Add a Conversion Name - **IMPORTANT:** this has **to be the same** name as the image below, just replacing the {{ param['name'] }} with the name of the Co-op Configuration created in the UI. 
   
   4.2 Select the 'Use different values for each conversion' option
   
   4.3 Select the 'Every' option to define how many conversions to count per click or interaction
   
   4.4 Click on the 'Create and Continue' button.

[[https://github.com/google/co-op-4-all/blob/main/images/google_ads_oci/5.png]]

5. Once the conversion action has been created, the conversions upload needs to be scheduled in order to import the conversions to Google Ads. 
   
   5.1 Click on the 'Uploads' menu in the left
  
   5.2 Select the source as 'HTTPS'
   
   5.3 Assign the source URL where the conversions will be pulled from. This URL can be obtained from the App Engine Dashboard in Google Cloud. 
      **IMPORTANT:** Replace the 'BrandConfig' string with the Co-op Configuration name defined in the UI. 
   
   5.4 Configure the 'Frequency' to 'Every 24 hours' to pull the latest conversions daily.
   
   5.5 Configure the 'Time' to '2:00 PM' or any other time in the afternoon after that.
   
   5.6 Click on the 'Save & Preview' button and the scheduler will be ready to pull the conversions.

[[https://github.com/google/co-op-4-all/blob/main/images/google_ads_oci/7.png]]