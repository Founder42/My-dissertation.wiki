# Suzaku
## XIS
### half-time spectrum: 

- filter time    

` xsel :> filter time UT `

The UT should be given in form yyyy-mm-ddThh:mm:ss.sss. Start and stop times must be separated by a comma.

` xsel :> save time keyboard ` 

to save GTI files for later use.

In this case, start time is `2014-05-19T06:38:31`, stop time is `2014-05-21T09:06:00` . GTI was wrote to file 
`suzaku_xis_half_keybd_gti001.xsl`

- filter region (the same region `xis1_sr.reg` as full-time observation) and extract source spectrum:

> For making the XIS1 spectrum, we used an annular extraction region with an inner radius of 1 and an outer radius of 4 .

        :> filter region    
        :> extract all    
        :> plot spectrum    
        :> save spectrum 


source file ` xis1_half_sr.pha `. 

- do the same with background region ( ` xis1_bk1.reg `) to get ` xis1_half_bk.pha `

- extract rmf file: ` xisrmfgen ` to get ` xis_half.rmf `

- extract arf file:   
      
```
> xissimarfgen
> Instrument Name: XIS1    
> source mode: J2000   
> source position: ra > 299.5904    dec > 35.2017    
> num of region: 1
> region mode: SKYREG
> region file: xis1_sr1.reg    
> limit mode: NUM_PHOTON    
> number of photons: 400000       
> input attitude file: ae409049010_cali2.att    
> input rmf file:    
> energy step file: medium    
```

get `xis1_half.arf`.    
 
- rebin: 

> We bin the spectra to oversample the spectral resolution by a factor of 3, and to a minimum signal to noise ratio of 30 after background subtraction.  

**oversample factor** means *no bin width should be narrower that 1/3 of the spectral resolution ( the FWHM of resolution at the central photon energy of the group)* . 

```
grppha
> chkey ......
> group 0 4096 3
> group MIN 900
```

- change BACKSCAL keywords: 

> A portion of the source extraction region includes inactive regions of the detector, and we accounted for this by adjusting the BACKSCAL keyword in the source spectral file.

Mannually calculated the source extraction region and choose the background extraction region to be the same area as the source extraction region to avoid this correction.

In this case, the equivalent size of the background extraction must be a box of _260 pix * 435.1162 pix_ . And the background region has been cut into two part laying in the opposite side of the source ( `xis1_bk.reg` )



### Full-time observation spectrum:
- do the same as above to get: `xis_full_sr.pha` , `xis_full_bk.pha` , `xis1_full.rmf` , `xis_full.arf`    
- something weird happened that the normalize count rate is higher in half obs than in the full one. Need to reproduce the full time obs.

## HXD

> The HXD data was analyzed in the standard manner using the perl script `hxdpinxbpi` and `hxdgsoxbpi` for PIN and GSO respectively. The modeled non X-ray background (NXB) was taken from public ftp sites, and cosmic X-ray background (CXB) was also subtracted based on previous HEAO observations (Gruber et al. 1999) for PIN. A 1 per cent systematic error was added for each spectral bin. In the spectral fitting, we used the energyresponses:  *ae_hxd_pinxinome1120110601.rsp* for PIN and *ae_hxd_gsoxinom_20100524.rsp* with an additional correction file ( *ae_hxd_gsoxinom_crab_20100526.arf*) for GSO.

### PIN

1. extract clean events.    
```
> aepipeline indir=./409049010 \
outdir=./409049010_out/hxd \
steminputs=ae409049010 entry_stage=1 \
exit_stage=2 clobber=yes instrument=PIN
```

2. download NXB: version 2.  [ae409049010_hxd_pinbgd.evt.gz](ftp://legacy.gsfc.nasa.gov/suzaku/data/background/pinnxb_ver2.2_tuned/2014_05/)   
> Cyg X-1 was observed at the XIS nominal position with a net HXD exposure of 107.0 ks, and detected up to 400 keV by GSO.  

3. CXB is calibrated by `hxdpinxbpi` according to [Bolt. 1987](http://adsabs.harvard.edu/cgi-bin/nph-bib_query?bibcode=1987IAUS..124..611B)  

4. rebin:  add 1 percent of systematic error to each bin.
```
grppha:
> systematics 0 256 0.01
```

### GSO

1. extract clean file:    
```
> aepipeline indir=./409049010 \
outdir=./409049010_out/gso \
steminputs=ae409049010 \
entry_stage=1 \
exit_stage=2 \
instrument=GSO \
attitude=./409049010/auxil/ae409049010.att \
housekeeping=./409049010/auxil/ae409049010.hk \
extended_housekeeping=./409049010/auxil/ae409049010.ehk \
makefilter=./409049010/auxil/ae409049010.mkf \
orbit=./409049010/auxil/ae409049010.orb \
timfile=./409049010/auxil/ae409049010.tim \
hxd_gsogpt=$CALDB/data/suzaku/hxd/bcf/ae_hxd_gsogpt_20110819.fits
```

hk files seems broken, [redownload](ftp://legacy.gsfc.nasa.gov/suzaku/data/obs/4/409049010/auxil/) it and retry    
done.

2. NXB was downloaded: ver 2.6 [ae409049010_hxd_gsobgd.evt](ftp://legacy.gsfc.nasa.gov/suzaku/data/background/gsonxb_ver2.6/2014_05/)

3. `hxdgsoxbpi` with the group file *gsobgd64bin.dat*

# NuSTAR

1. spectrum extraction:    
> We used a 150 circular extraction region for the source spectrum, and a 100 region for the background, taken from an area of the detector not strongly contaminated by source counts (i.e. the furthest away part of
the field from Cyg X-1). The source flux is at least an order of magnitude higher than that of the background over the whole band, so variations in the background with position or off-axis angle will not affect our results.

[caldb download](https://heasarc.gsfc.nasa.gov/FTP/caldb/data/nustar/fpm/bcf/)

```
> nupipeline
> nuproducts
```

2. rebin the data:    
> The NuSTAR spectra are binned to oversample the spectral resolution by a factor of 3, and to a minimum signal to noise ratio of 50 after background subtraction.

```
grppha:
> group 0 4096 3
> group MIN 2500
```

PS: a note for how to insert equation in github:

![equation](http://latex.codecogs.com/gif.latex?\frac{5+4+(2-3-(6+\frac{4}{5}))}{3(6-2)(2-7)})


