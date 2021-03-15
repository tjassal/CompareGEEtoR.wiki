### This directory is helpful, but also see VegCond-Sundarbans for a more thorough comparison of GEE and Landsat surface reflectance from EarthExplorer. In that dir, see Tim_GEE_Test_troubleshoot.R:

* ### Tim compared multiple GEE NDMI outputs (from single image all obs; and single image that screens for clouds) 
### with each type of Landsat data (Collection 1 - Level 1, C1-L2; C2-L1; C2-L2)
* Conclusion: GEE USGS Surface Reflectance Tier 1 uses Collection 1 - Level 2 (on-demand from EarthExplorer) imagery. So use that to check GEE scripts.  

Some clarifications on Landsat Surface Reflectance in GEE. Note: there was a few messages on this topic in the #general thread (see 2/8/21), but they were incorrect and it fits better here.

Collection 2 - Level 2 = latest and greatest in earth explorer
Surf Refl Tier 1 = latest and greatest in GEE

However, if you ever want to check your GEE script by downloading Landsat data (in R, ArcGIS, QGIS, etc.) from EarthExplorer you need to use Collection 1 - Level 2 (on-demand). In Mainul’s study area, I checked a GEE script against Collection 2 - Level 2; C2L2; C1L1, C2L2. The on-demand product cannot be downloaded in real-time, you have to ‘order it’ and submit the order and you’ll receive an email on hwo to download an hour or two later.

I suspect that GEE will incorporate Collection2-Level 1 or 2 at some point in the future and we will need to  revisit in the future.
The Remote Sensing/GEE/USGS communities have done an atrocious job communicating this info to user’s 😐 
 