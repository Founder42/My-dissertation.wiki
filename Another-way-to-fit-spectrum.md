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
2. `170427_good.xcm`  
  **data** : nuA & nuB
  **model** : _gabs*const*(powerlaw+gaussian+gaussian+pexrav)_  
  **discussion** : good. Trying to add XIS1 & PIN
# Physical model