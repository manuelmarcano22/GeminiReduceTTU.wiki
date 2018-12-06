# Welcome to the GeminiReduceTTU wiki!



## First Step

After installing Astroconda with iraf, pyraf and the gemini package had to install 32bit glibc libraries on my system. On Linux Mint it was:

``sudo apt-get install gcc-multilib``



## Organize Files


As stated in [Creating an Observing Log](http://ast.noao.edu/sites/default/files/GMOS_Cookbook/Processing/Supplement.html#gen-obslog). The first step should be to separate raw calibration exposures and raw science exposures into a raw directory. This is under the data directory in my git repo. There are two ways at least. One creating an sqlite3 database. I would try this first.

To do this downloaded all the data from the tar and bz2 to fits file. 

`bunzip2`



## [Reduction of Multi-Object Spectra with PyRAF](http://ast.noao.edu/sites/default/files/GMOS_Cookbook/Processing/IrafProcMOS.html)

## Comments

No dark present

Arcs or GCAL flats taken before or after science exposures, for example, need to be used as MasterCal reference files for the associated science exposures.



# Cosmic Ray

have to onlcude login.cl in earch directoy and also lacos.pr under the pyraf direfgoty.




Reject Artifacts

(http://ast.noao.edu/sites/default/files/GMOS_Cookbook/Processing/IrafProcIFU.html#basic-processing)

Cleaning the exposures of cosmic rays is important for the standard stars, but essential for the science spectrograms. Perhaps 4 or 5 iterations will be necessary, at least for the science exposures. Note that the gemcrspec task requires that the lacos_spec.cl task be installed (see Add-on Task for CR Rejection). This task will run for quite awhile, perhaps overnight on a desktop machine....

unlearn gemcrspec
gemcrspec.logfile="gemcrspecLog.txt"
gemcrspec ("@rgAllfiles.txt", "x@rgAllfiles.txt", sigfrac=0.32, \
   niter=4, fl_vardq+)

# Replace bad pixels (CRs & bad collumns) with interpolated values.
unlearn gemfix
gemfix.logfile="gemfixLog.txt"
gemfix ("x@rgAllfiles.txt", "px@rgAllfiles.txt", method="fixpix")

Note that lacosmic does not completely clean the CRs, although they are marked in the BPM, and it does not deal well with bad columns. Thus the final interpolation above over bad pixels with gemfix is necessary, and vital for downstream processing.

Caution

Again, this is the place where the scattered light and QE corrections would appear in the processing workflow.








No standard Star:

**Wavelength Calibration

Image rectification and wavelength linearization depend upon the wavelength calibration, using the arc lamp exposures taken immediately before each sequence of science and standard star exposures (see Wavelength Calibration). In this case, the default medium-resolution line list will work well. The fit to the dispersion relation should be performed interactively, but for expediency we will use a previously determined functional fit.**. Should check this

# Observational Tool

Downloaded [Observing Tool](https://www.gemini.edu/sciops/observing-gemini/phase-ii-and-s/w-tools/observing-tool)


## Instrument:

Grating: R400+ G5325

## Useful links

- [GEMOS Data Reduction Cookbook](http://ast.noao.edu/sites/default/files/GMOS_Cookbook/)
- [Reduction of Multi-Object Spectra with PyRAF](http://ast.noao.edu/sites/default/files/GMOS_Cookbook/Processing/IrafProcMOS.html)


-[Gemini Workshop 2010](https://www.noao.edu/meetings/gdw/files/Carrasco_GMOS.pdf)

-[Workshop All](https://www.noao.edu/meetings/gdw/)

-[bad Column ](https://gmos-ifu-1-data-reduction-tutorial-gemini-iraf.readthedocs.io/en/latest/badcolumn.html)


# Miscellaneous

To plot the region need to open as Mosaic WCS. Then can put the region. The regionis is 300 x 0.5 arcsec. have to put the angle and that is in the header or observation log. Also top know which one is it serach for the adquisition ones and probably the what that has ROI as Full  


 Order here: "https://gmos-ifu-1-data-reduction-tutorial-gemini-iraf.readthedocs.io/en/latest/_images/GMOSIFU-DRChart_cosmetics.png"

# To install pyds9

after clone and sertpup
sudo apt-get install libxpa-dev

https://www.gemini.edu/sciops/instruments/gmos/multiobject-spectroscopy

