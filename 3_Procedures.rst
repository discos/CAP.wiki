
.. _E_Procedures: 

 
============================
Procedures: full description
============================
Here follow the detailed descriptions and instructions in order to use the different procedures.
 


separate.pro
============
This procedure separates the acquisitions into sub-folders, depending on the frequency band and the calibrator/skydip/target nature of the scan.
Launch the procedure and select the PARENT FOLDER, the one containing the YYYYMMDD subfolder(s) composing the dataset you want to reduce. 
 
The usable RF bands are hard-coded.
The original version of this procedure considers the following bands and frequency boundaries (MHz)::
 
  pbounds=[300,1000]
  lbounds=[1000,2000]
  sbounds=[2000,4000]
  cbounds=[4000,8000]
  xbounds=[8000,10000]
  kbounds=[18000,26500]
 
If observing with more than one sub-band in the K-band RF range, specify /multiK as in::
 
  IDL> separa, /multiK    (in this case, kbounds=[18000,20000,23000,26500])
 
Default flux density calibrators are considered to be 3C48, 3C123, 3C286, 3C295, NGC7027.
When wanting to specify a custom list of calibrators, provide an external text file
containing as columns the source names and the flux densities already computed for the observed frequency (the same list must be used when running "runcalib"), and then use::
 
  IDL> separa, /extlist





opacity.pro
===========
The program estimates Tau0 values from skydips (DISCOS FITS format). 

At startup a dialog box appears: select the folder holding
either the skydip FITS files or the subfolders containing them. 

The fitting procedure exploits the following algorithm: 
CURVEFIT, exponential fitting, with partial derivatives, 2 free parameters.
Using a fixed Tatm, it estimates T0 and Tau0.

The employed function is::

  Tsys - T0 = Tatm*(1- exp(-Tau0*x))

where x = airmass = 1/sin(El)

By default, the program uses initial guess values for T0::

  Tric = T0 = 9 K @ 4.5-7.7 GHz
  Tric = T0 = 24 K @ 8.0-10.0 GHz
  Tric = T0 = 30 K @ 18.0-26.5 GHz

(the observed freq is read insite the FITS file itself)
Users can indicate a custom value for T0, by passing the argument t0=ddd.d
in the command line. 

Tatm is derived from the weather parameters recorded in the FITS content::

  Tamb = average of the measurements stored in the file, converted to K
  Tatm = 0.683*Tamb + 78 (this value is kept fixed within the fitting procedure) 

If users want to use a different relation, they might do so by providing
their own parameters (m and q) so that Tatm will be computed as::

  Tatm = m*Tamb +q 

As concerns the zenithal opacity Tau0, the pre-fitting guess values
are estimated by means of a simplified relation, deriving the opacity 
through the Tsys values measured near 30° and 90° of Elevation::
 
  init_tau=alog(2/(1+sqrt(1-4*(Tsys30-Tsys90)/Tatm)))

Such Tsys values are extracted from the Tant datastream inside the skydip,
by selecting the nearest available samples.   

By default, a skydip is considered to span between 20° and 87° of elevation.
The elmin ed elmax optional parameters can be used when needing to specify custom ranges.

OUTPUT: 
The program generates a Tau.txt file containig the Tau0 estimates, plus a skydip_fit.ps 
file showing various plots in multi-plot pages.
Using the /allplots option, each FITS will produce an on-screen plot, automatically 
saved into a separate .jpg file.  

EXAMPLES::

  IDL> opacity, elmin=25, elmax=85      exploits the skydip data in the 25°-85° elevation range only
  IDL> opacity, elmin=28                exploits the skydip data in the 28°-87° elevation range
  IDL> opacity, t0=40                   imposes that T0 is 40 K
  IDL> opacity, /allplots               produces individual plots (on screen and in JPG files)
  IDL> opacity, m=0.5, q=100            computes Tatm as Tatm = 0.5*Tamb + 100


dataflagging.pro
================


runcalib.pro
============


c2jtimeline.pro
===============


runtarget.pro
=============


srcaver.pro
===========