# Welcome to the Co-op4All Wiki!

### How to start using Co-op4All?

1. Download the code and deploy the solution.
2. Select the brands to run the co-op campaigns with.
   
   2.1 Check with each brand the UTM parameters and filters for the configuration (brand, product name or product SKU).
3. Configure the co-op parameters in Google Tag Manager to gather the required information to filter the data. See more details [here](https://github.com/google/co-op-4-all/wiki/Google-Tag-Manager-(GTM)-Configuration).
4. Go to the UI in App Engine and register the retailer(s).
5. In the same UI, add new co-op configurations for the selected brands.
6. Configure the Offline Conversions Import for Google Ads (optional if only using the reporting part of the solution). See more details [here](https://github.com/google/co-op-4-all/wiki/Conversion-Import-Configuration-Process-in-Google-Ads).
7. Configure the Offline Conversions Import for Campaign Manager / DV360. (optional if only using the reporting part of the solution). See more details [here](https://github.com/google/co-op-4-all/wiki/Conversion-Import-Configuration-Process-in-Campaign-Manager-DV360
).
8. Monitor the solution and check the generated tables in BigQuery.
9. Connect each generated table to the Data Studio template (one dashboard per brand). See more details [here](https://github.com/google/co-op-4-all/wiki/Data-Studio-Dashboard-Configuration).

Before implementing Co-op4All, please review carefully each section of the wiki for more information.
