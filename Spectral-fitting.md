# Observations and spectral fitting range:

| Instrument    | alias | range (keV)     |
| ------------- | ----- | --------------- |
| nuA           | 1a    | 3-79            |
| nuB           | 2a    | 3-79            |
| PIN           | 3b    | 12-70           |
| GSO           | 4c    | 40-600          |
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


## *XSTAR* 

- [ ] grid spilting?
- [ ] input spectrum

# Iron-line fitting

## New relxill
***

***
