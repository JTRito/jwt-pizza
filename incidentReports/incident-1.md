# Incident: 2026-12-05 19:40:00

## Summary

Between approximately UTC 19:40 and UTC 20:20, the JWT Pizza Factory was down and unable to make any pizzas. This was due to a planned chaos test. The event was discovered due to Grafana metric monitoring and log monitoring. By calling the proper endpoint found in the logs returned by the service, the chaos test was ended and normal functionality was restored

## Detection

The incident was detected when an anomaly was noticed within Grafana metric monitoring. Simulated traffic that was returning 200 suddenly started returning 500 errors. Simulated revenue crashed to O, as did successful pizza purchases, while creation failures rose by approximately 100%. 

Alarms were configured for pizza purchases, but the threshold was set too high, so they were not fired. Alarm thresholds will be reviewed and adjusted so that they are more in line with expected results.

## Impact

While there were no tickets or social media posts as this is a prototype and there is no current actual traffic, between 19:40 and 20:20 all users would have been completely unable to order pizzas. They would have experienced difficulties checking out. 

## Timeline

All times are in UTC

- _19:40_ - First documented unexpected 500 pizza creation error recorded
- _20:15_ - Anomaly noticed in Pizza Purchases Grafana panel and logs.
- _20:19_ - HTTP 500 logs examined, endpoint to end chaos test discovered
- _20:20_ - Endpoint called in Google Chrome, chaos ended. Expected functionality resumed.
 

## Response

My response was slower than usual due to improper alarm configuration for the simulated traffic. A proper alarm configuration would have alerted me at approx. 19:41 or 19:42.

## Root cause

The cause of this outage was due to a planned chaos test occuring between the hours of UTC 15:00 - 22:00. 

## Resolution

By examining the error logs captured by Loki to determine the point of failure, I found an endpoint to end the chaos test. Time to mitigation was significantly shorter than the detection time, but with more practice on how to query Loki for logs with a specific HTTP status code, mitigation time could have been cut in half. 

## Prevention

This was a chaos test, no other incidents have occurred with this root cause.

## Action items

Inspect alarm thresholds to be more in line with expected traffic and tests.
