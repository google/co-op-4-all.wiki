# Data Models
Data model configurations for retailers and co-op campaigns.

In order to start the execution of a co-op campaign, it is required to add the retailer(s) configuration first. Once the retailer is created, several brand or co-op configurations can be added under that retailer. 

### CoopCampaign Configuration

| Field        | Type         | Description  |
| ------------ | ------------ | ------------ |
| name         | string       | The name of a coop campaign it's also used as a table name in BigQuery so it must be unique. |
| retailer_name| string       | The retailer where the campaign is running. It corresponds to a bigquery dataset and it must be unique. |
| utm_campaings| array        | A list of utm_campaign parameters for a particular coop camping. It is used to filter data that goes into the dashboard. |
| filters      | array        | An array containing the type of filter for a coop campaign (product_name, sku or brand) and a list of parameters. Type can be the name of any BQ export column: [{"type": "product_name", data: ["productA", "productB"...]}]. |
| destinations | array        | An array of destinations to push conversions to. Example: [{"type": "google-ads", "google_ads_customer_id": "000-000-000"}]. |
| attribution_window | int    | Defines how far back to look for conversions for a particular transaction. The default is 7 days and a max of 30 days. |
| is_active    | bool         | If true, campaign data will be updated daily for this campaign. If false, data will not be updated. |
| created_at   | datetime     | Campaign configuration creation date. |
| modified_at  | datetime     | Campaign configuration modification date. |
| bq_updated_at| datetime     | BQ Brand tables modification time. |

### Retailer Configuration

| Field        | Type         | Description  |
| ------------ | ------------ | ------------ |
| name         | string       | Retailer’s name must be unique and can't be modified. It has to be removed and re-created. |
| bq_ga_table  | string       | Table containing Google Analytics 4 export data. Ex: gcp-project.dataset_name.events_* |
| bq_retailer_dataset| string | Name of the dataset that will contain transactions and sessions data for a particular retailer (must be unique). |
| time_zone    | string       | Time zone of the GA4 accounts for this particular retailer.  |
| max_backfill | int          | Max number of days to backfill transaction and session data after creating a retailer. Default is 3 days. |
| is_active    | bool         | If true, campaign data will be updated daily for this retailer. If false, data will not be updated. |
| created_at   | datetime     | Retailer configuration creation date. |
| modified_at  | datetime     | Retailer configuration modification date. |
| bq_updated_at| datetime     | BQ Brand tables modification time. |

