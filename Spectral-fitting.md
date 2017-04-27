# Observations and spectral fitting range:

| Instrument    | alias | range (keV)     |
| ------------- | ----- | --------------- |
| nuA           | 1a    | 3-79            |
| nuB           | 2a    | 3-79            |
| PIN           | 3b    | 20-38 & 43-70   |
| GSO           | 4c    | 60-300          |
| XIS1_half     | 5d    | 1.2-1.7 & 2.5-9 |
| XIS1_full     | 6d    | 1.2-1.7 & 2.5-9 |

# Broadband fitting

- [ ] simultaneous braodband fitting    
    - whether to use half or full XIS1 (does the power index ![equation](http://latex.codecogs.com/gif.latex?\Gamma) vary among them? Why?)
    - whether to add systematic error to them?

_**TBABS**_ ![equation](http://latex.codecogs.com/gif.latex?\n=6.0\times10^{21}cm^{-2})

1. **try** : 001    
 **model** :  `const*TBABS*powerlaw`    
 **data** : 5d,6d    
 **result** : 
   
| obs | PhoIdex | error  |
| --- | ------- | ------ |
| 5d  | 2.1358  | 0.0019 |
| 6d  | 2.182   | 0.003  |

 **discussion** : not sure whether this is a large deviation, requires a broad-band fitting with all obs.

2. **try** : 002    
**data** : all    
**discription** : when all PhoIdex are linked, chi-2 is larger than when we free XIS. And the deviation is not small. I found that there exists a deviation in PhoIndex between NuSTAR and XIS1, but the deviation between half and full XIS1 is rather small. Here I ignore channels in GSO higher than 400keV to avoid an unstable cutoff. Maybe I should try to add some systemetic error?     
**model** :  `const*TBABS*powerlaw`    

3. **try** : 003   
 **model** :  `const*TBABS*(cutoffpl+diskbb)`    
 **data** : without 6d    
 **result** :  At last I found that I didn't excluded the 38-43 keV channel of PIN. The results is nonsense. (sad...)

4. **try** : 004   
 **model** :  `const*TBABS*(cutoffpl+diskbb)`    
 **data** : without 6d    
 **result** : with the correct fitting range. soft excess and high energy cutoff are not eliminated.

5. **try** : 005

## *XSTAR* 

- [x] grid spilting? 400 grids
- [x] input spectrum: powerlaw with the index of 1.63 and temperature with the diskin temperature of 0.53 keV    
I adjusts the `xstinitable.par`.

# Iron-line fitting

## New relxill
***

***


