1. In xspec, `lmod relxill_nk /opt/tools/relxill_exportvers`    
2. `mod relxill_nk`    
3. `defpar_type` freezed to zero    
   `defpar_value` scale to -1 to 1    
4. unscale the defpar: 

```shell
python unscale.py <spin> <defpar_value>
```    
5. when doing `steppar` 

```shell
python un