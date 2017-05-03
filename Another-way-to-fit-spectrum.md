# Instrument Correction
  - Use overlap part.

# Phenomenological model
1. `170426_good.xcm`  
    **data** : nuA & nuB  
    **model** : _const*(powerlaw+gaussian+gaussian+pexrav)_  
    **discussion**:  
    - only nustar cannot constrain high energy cutoff. But with GSO the calibration correlation will be wrong. 
    - a hard tail  
  **probable solution** : 
    - use GSO to get a cutoff. use PIN XIS NuAB to get broadband continuum. Use XIS and NuAB to get Fe-line and rexill.
    - polish this fit until by adding a gaussian absorbtion.
2. `170427_nuAB_good.xcm`  
  **data** : nuA & nuB
  **model** : _gabs*const*(powerlaw+gaussian+gaussian+pexrav)_  
  **discussion** : good. Trying to add XIS1 & PIN
3. `170428_nuABPIN_good.xcm`  
  **data** : nuA & nuB & PIN  
  **model** : same as 2
4. `170428_nuABPXIShalf_good.xcm`  
  **data** : nuA & nuB & PIN & XIS1_half  
  **model** : same as 2  
  **discussion** : when include XIS1 up to 2.5-9 keV the fit is consistent with the previous results. However, a strong cut-off in soft band and a hard tail are observed. Soft band extinction may because of absorption. Hard tail may because of **comptonization and reflection** ? 
# Following tries:
- [ ] add gso
- [ ] cutoffpl
- [ ] xstar
- [ ] diskbb
- [ ] comptonTT 
- [ ] Compton hump 
# Physical model  
  **const*TBABS*XSTAR_abs*gabs*(diskbb+gaussian+relxill/lp+powerlaw)**