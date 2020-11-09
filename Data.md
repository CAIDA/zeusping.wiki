# ZeusPing Data

## Warts files

###  Current Swift container storage occupancy
* ``zeusping-warts`` container in IODA project:
  * 7TB as of Sep 1 2020
  * speed at which it's growing ``10M -> 3GB per round -> 30 GB per hour --> 
22 TB per month``
  * If we ping 3 times as many addresses, we will need roughly 60 - 70 TB per month``
  * If we keep one month of raw data and 2 years of processed data (processed data is roughly 1TB per month), then 100TB will keep us going for the next 2 years.
  * We will also want to probe Ghana, Iran, Germany. Factor in how much those extra logfiles would cost

### Using CPUs on zeus

TODO