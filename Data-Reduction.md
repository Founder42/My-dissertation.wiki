# Suzaku
## XIS

1. half-time observation: 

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
        :> save spectrum resp=yes


source file ` xis1_half_sr.pha ` , rmf and arf files are combined into ` xis1_half_sr.rsp` 

- do the same with background region ( ` xis1_bk1.reg `) to get ` xis1_half_bk.pha `


