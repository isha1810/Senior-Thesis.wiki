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

Meaning of these inputs:
- `--pn-order` : In the parameter space of BHBH binaries where each point corresponds to a distinct BHBH system (with parameters = coordinates of the point), we need a measure of distance, i.e. a metric. Given two points in this parameter space, this metric can be used to compute the amount of correlation between waveforms corresponding to each of those points, or in other words the "distance" between them. The further apart those points are, the higher will be this "distance" and lower will be the correlation between the waveforms.
- `--f-low`, `--f-upper` : Note that computing "distance" or correlation between two points in the parameter space requires computing a correlation integral. These frequencies are the lower and upper frequency cutoffs of that integral.
- `--delta-f` : this is the sampling rate used (in frequency space) when generating the template waveform corresponding to any point in the parameter space.
- `--min-mass?`, `--max-mass?` : ranges of individual BH masses within which to place templates.
- `--psd-model` : this is the noise model for LIGO interferometer one wants to use when computing the correlation integral that gives the "distance" between points in BH-BH parameter space. The choice `aLIGOZeroDetHighPower` corresponds to the design noise curve that LIGO hopes to achieve at the end of its construction.
- `--min-match` : This is the most crucial part. See figure 1 and its discussion in [this paper](https://arxiv.org/pdf/gr-qc/9808076.pdf) for its interpretation. Loosely speaking, for an arbitrary incoming signal this is the minimum fraction of its optimal SNR that you want to recover. Values closer and closer to 1 lead to a denser and denser bank, and values further away from 1 would give a sparser bank. Requiring a minimal match of exactly 1 would give an infinitely dense bank - which means if you want to recover all of the SNR for all incoming signals, you must have a template in your bank corresponding to every possible signal (which are infinite). Therefore one compromises, and over the decades LIGO data searches use banks that recover 0.97 of the optimal SNR for every possible signal.


Template banks are output in an XML format that can be explored with available tools, such as `ligolw_print`. This should be available on LDG clusters as is.



## Filtering a set of simulated signals with your template bank

[This machinery](http://pycbc.org/pycbc/latest/html/banksim.html) in pycbc works quite well for this purpose. For your project this will be utilized often.
