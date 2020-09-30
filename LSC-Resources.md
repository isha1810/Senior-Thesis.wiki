# Information on useful LSC computing resources

(Don't forget to login to the pages below with `LIGO.org` credentials, or you'd see very limited parts of each page!)

- Getting started with the LIGO Data Grid (LDG) - [this wiki](https://wiki.ligo.org/Computing/LDG/GettingStarted)
- Request for an account on the LDG - [here](https://grouper.ligo.org/ldg/manage/)
- Once your LDG account has been created, you can directly `ssh` into available machines using your `LIGO.org` username and password. For e.g. do

[[https://github.com/isha1810/Senior-Thesis/blob/master/images_for_wiki/ssh_ligo_001.png|alt=octocat]]

and then input password:

[[https://github.com/isha1810/Senior-Thesis/blob/master/images_for_wiki/ssh_ligo_002.png|alt=octocat]]

Upon login, you will see a list of machines that you can use on the CIT cluster along with their hardware specs. **Choose any of the** `*-pcdev*` **machines for development, but when submitting jobs to the cluster, use** `ldas-grid`.


# Information on useful GW data-analysis resources (using `pycbc`):

## Making search template banks

There are detailed tutorials on how to make a bank of templates for non-spinning binaries / aligned-spin binaries, using different algorithms [here](http://pycbc.org/pycbc/latest/html/tmpltbank.html). For e.g. a bank over non-spinning space can be constructed with

```
pycbc_geom_nonspinbank \
 --pn-order twoPN \
 --f0 40 \
 --f-low 40 \
 --f-upper 2048 \
 --delta-f 0.01 \
 --min-match 0.97 \
 --min-mass1 2.0 --min-mass2 2.0 \
 --max-mass1 3. --max-mass2 3. \
 --calculate-ethinca-metric \
 --filter-cutoff SchwarzISCO \
 --psd-model aLIGOZeroDetHighPower \
 --output-file myNonSpin.xml \
 --verbose
```


## Filtering a set of simulated signals with your template bank

[This machinery](http://pycbc.org/pycbc/latest/html/banksim.html) in pycbc works quite well for this purpose. For your project this will be utilized often.
