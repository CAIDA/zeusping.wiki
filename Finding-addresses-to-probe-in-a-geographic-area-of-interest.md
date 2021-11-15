
### Find candidate addresses geolocating to the areas we care about, and their ASes ###

Run the following script from zeus.caida.org to get addresses geolocating to each of the 50 states in the U.S., along with their AS information:

```python automate_select_addrs_for_survey.py state us allusstates```

The output will be in:

```/scratch/zeusping/probelists/us_addrs/```

### Select addresses for probing ###


Within each state, we will select addresses from major residential addresses that are likely to respond to probes. We investigated historical ISI hitlist data and we also conducted our own scans (where we probed every address in major residential ASes in a given U.S. state) to determine which ASes to probe in each state. Data about which ASes we should probe in each state is available in:

```
zeusping/find_addrs/data/surveyed_*
```

E.g.:

```
ramapad@zeus:~/zeusping/find_addrs/data$ cat surveyed_CA_ME
CA 46375:2-22773:2-33363:2-7065:2-20001:2-20115:2-7922:2-5650:2
ME 11351:2-13977:2-5760:2-7922:2```

Select addresses thus:

```python select_addrs.py /home/ramapad/zeusping/find_addrs/data/surveyed_CA_ME CA_ME 2 /scratch/zeusping/probelists/us_addrs/ _20211113```
