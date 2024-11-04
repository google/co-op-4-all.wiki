# GTM Configuration (**DEPRECATED** - THIS SECTION IS NOT REQUIRED FOR THE MAIN BRANCH VERSION)

Specific parameters need to be sent to Google Analytics 4 in order to filter/capture the required data from the BigQuery Export in BigQuery. Those parameters need to be configured using Google Tag Manager before using Co-op4All. The parameters will be sent as event parameters to GA4.

### Create 3 variables in GTM
  1. Campaign: A url type variable to read the utm_campaign parameter - To store the campaign name.
  2. Gclid: A url type variable to read the gclid parameter - To store the gclid Google identifier
  3. Dclid: A url type variable to read dclid parameter - To store the dclid Google identifier

[[https://github.com/google/co-op-4-all/blob/main/images/coop_campaign.png]]

### Edit the GA4 Configuration

  1. Edit your GA4 configuration tag to include the variables as custom parameters

[[https://github.com/google/co-op-4-all/blob/main/images/ga4_config.png]]
