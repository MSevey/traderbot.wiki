# TraderBot
## Contents
1. Overview 
2. MVP
3. Packages
4. Workflow
5. Milestones
6. Open Source

## Overview
The `TraderBot` is an application that is designed to interact with an exchange and trade an asset automatically based on set parameters.

## MVP
The MVP of this `TraderBot` will consist of a resilient application that can make trades on an exchange and send emails detailing the current metrics.

In this context, resilient means that that the application can be run on a server/machine with a high degree of uptime and little to no need for human interaction.

The metrics emailed out will contain diagnostic information as well as information needed to improve the performance of the `TraderBot`.

## Packages
### API
The `api` package is meant to be an interface for handling API calls using the `golang` `net` package. This package also contains the code for interacting with various exchanges' APIs, each exchange has its own file.

### Mail
The `mail` package is meant to be an interface for sending emails.

### Trader
The `trader` package is where the buying and selling algorithms are developed.

### Metrics
the `metrics` package is where the diagnostic information is calculated to help determine the health of the trader.

## Workflow
The workflow for the MVP is to follow a very basic "buy low, sell high" trading methodology by tracking the price of pre-set assets on an exchange. There will be minimum percent change thresholds for price increases and decreases, once those thresholds have been exceeded the price of the asset will continue to be monitored until the price switches direction.  If this price direction switch is considered significant, an order to buy or sell will be submitted.

The intention is to try and maximize on the potential gain on each order versus focusing on quantity of orders.  Put another way, if the price is going down, the `TraderBot` should wait and buy at the lowest amount versus buying and then seeing the price continue to drop, same for selling when the price is going up.  

**Example:**\
Let's use the price increase threshold of 5% and a price change threshold of 1%. If the price of asset A increases from $100 to $105 then it has met the price increase threshold and is eligible for a sell order. If the price of asset A continues to increase, the sell order will not be submitted and the price will continue to be monitored.  Now say the price of asset A had reached $110 and then dropped back down to $109 the sell order would still not be submitted as the price change threshold has not been met yet. If the price continues to drop to $108 then the sell order would be submitted.

## Milestones
* MVP - January 2019
* v1.0 - TBD

## Open Source
This is an open source project. Others are encouraged to fork and contribute to the repository.