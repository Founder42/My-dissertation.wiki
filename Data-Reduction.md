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

- filter region (the same region as full-time observation) and extract source spectrum:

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
 
 
- add sr, bkg and rsp together:  **later**

### Full-time observation spectrum:
- do the same as above to get: `xis_full_sr.pha` , `xis_full_bk.pha` , `xis1_full.rmf` , `xis_full.arf`


