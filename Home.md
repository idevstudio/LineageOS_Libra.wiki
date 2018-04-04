Welcome to the LineageOS_Libra wiki!

Issues:
1. Camera is not working. -- fixed. 
   By replacing the /system/vendor/bin/linker and linker64
   Current linker cannot load the shim so file. 
   Current linker needs TARGET_LD_SHIM_LIBS for including the SHIM libs. LD_SHIM_LIBS cannot be used. 
   Solution: add TARGET_LD_SHIM_LIBS to the BoardConfig.mk.
2. GPS is not working. 
3. Camera Icon is not on app list. -- fixed. by clearing cache and date
