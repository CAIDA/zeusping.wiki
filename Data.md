# ZeusPing Data

## Warts files

###  Current Swift container storage occupancy
* ``zeusping-warts`` container in IODA project:
  * 7TB as of Sep 1 2020
  * speed at which it's growing ``10M -> 3GB per round -> 30 GB per hour --> 
22 TB per month``
  * If we ping 3 times as many addresses, we will need roughly 60 - 70 TB per month. 
  * The processed data, which take up 1/50th of the storage, is sufficient to allow outage detection. The processed dataset discards RTT info, however, and will therefore not allow us to study latency. But given that latency analysis is not in our immediate horizon, perhaps this is Ok, given the substantial reduction in storage space requirements.
  * If we keep one month of raw data and 2 years of processed data (processed data is roughly 1TB per month), then 100TB of Swift storage will keep us going for the next 2 years.
  * We will also want to probe Ghana, Iran, Germany. Factor in how much those extra logfiles would cost.
  * It could cost us $30K to get 30 additional TB of Swift storage (although we need to confirm with Dan).

### Using CPUs on zeus

TODO