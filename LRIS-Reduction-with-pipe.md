Log into x2go

Stefano runs this as himself. Example in:
/dark/valenti/data

cd 20180916_lris

There is an IDL pipeline, need to set paths to IDLAstro, coyote, lpipe, idlutils
more /dark/hal/.bachrc to see commands to do this
put all data and calibration data in a directory. cd to that directory.

Start idl
`.compile lpipe`
`run lpipe`

Pipeline is good but sometimes misses the object. Look at spectra and if the spectrum was missed, then change the aperture for that object

produce ascii files: `lris*.spec` that have the header and then data

`lrisplotall`
creates [`lrisspectra.ps`](`http://lrisspectra.ps/`)

`setapertures`
shows objects and extraction regions
select center (or width) on left and then drag on plot

When finished setting apertures:
`lpipe, start=‘extract’, /redo`
This does only the extraction and uses the new apertures
We have not fixed the wavelength calibration, this may be off by 30 pixels