# /loq/loc_data

Provides Snapchat™ with your current location for displaying Geofilters / Weather info.

## Request

* `checksums_dict`
* `lat`: Latitude
* `long`: Longitude
* `loc_accuracy_in_meters`: Accuracy of the phone's location
* `req_token`
* `timestamp`
* `username`

## Response

* `location`
    * `filters`
    * `lens_filters`
    * `our_story_auths`
    * `pre_cache_geofilters`
    * `weather`
        * `celsius`
        * `fagrenheit`
        * `latitude`
        * `longitude`
        * `timestamp`
* `server_info`
    * `response_checksum`
    * `response_compare_result`
    * `response_compare_results_dict`
    * `server_latency`

# /bq/and/find_nearby_friends

## Request

* `accuracyMeters`: Accuracy of the phone's location
* `lat`: Latitude
* `long`: Longitude
* `action`: `update`
* `totalPollingDurationMillis`: The amount of time the application has been polling for in milliseconds
* `req_token`
* `timestamp`
* `username`

## Response

* `nearby_snapchatters`: Array of nearby Snapchat™ usernames
* `polling_interval_millis`: The server decides the polling interval apparently

