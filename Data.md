# ZeusPing Data

###  Current Swift container storage occupancy
* ``zeusping-warts`` container in IODA project. This container contains the ``raw`` log files that are output by Scamper:
  * speed at which it's growing ``10M addresses -> 450 MB per 10-minute round -> 2.7GB per hour -> 65GB per day -> 2 TB per month``
  * If we ping 10 times as many addresses (100M addresses in total), we will need roughly 20 TB per month to store the raw files. 

* ``zeusping-processed`` will contain processed ZeusPing files. 
  * The first level of processed data keeps track of how many pings were sent and how many responses were received for each address.
  * This first-level data, which takes up ~1/10th of the storage, is sufficient to allow outage detection. The processed dataset discards RTT info, however, and will therefore not allow us to study latency. But given that latency analysis is not in our immediate horizon, perhaps this is Ok, given the substantial reduction in storage space requirements.
  * speed at which the first-level is growing ``10M addresses -> 300MB per hour -> 7.2GB per day -> 216 GB per month``
  * If we ping 10 times as many addresses (100M addresses in total), we will need roughly 2.2 TB per month to store the first-level processed data.

### Planning for proposals
  * Suppose we ask for 30 TB from Cisco.
  * 30 TB would allow us to keep just about 1 full years' worth of processed data, with some breathing room. We will not retain ``raw`` log files.
  * It would cost us $5K to get ~30 additional TB of Swift storage (awaiting confirmation from Dan).