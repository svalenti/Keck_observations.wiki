Connect to dark

`source activate halenv`

# Log observations
`python /dark/hal/git/sndavis/spectrascript/ingestlog_kast.py/ --directory /dark/hal/data/DATADIRECTORY/`

example:

`python /dark/hal/git/sndavis/spectrascript/ingestlog_kast.py/ --directory /dark/hal/data/20250209_Lick/rawdata/`

# Setup/Pre-Reduction

`cd` to your data directory with the raw data files

`python`

`>import kast`

`>exit()`

`kastpreredu.py`

`mkdir testredu` (you can name this directory whatever you want)

Move the following files into `testredu`
* `<SNname>*`.fits
* `<StandardStarName>*`.fits
* `arc*`.fits 

`cd` into `testredu`

# Main Reduction

To view all options: `kast1D.py -h`
* `cosmic` cleans cosmic rays
* `extract` marks the trace
* `wave` wavelength calibration
* `sens` conducts a two-part sensitivity function on standard stars (fit on blue and fit on red separately)
* `flux` applies the sensitivity function on science spectra
* `combine` combines multiple exposures and stitches the red and blue sides together
* `atmo` corrects for atmospheric effects (telluric lines)

To run each individual stage interactively:

`kast1D.py --stage <stage> -i -F`

To run a particular stage and all subsequent stages automatically, add a + sign in front of the stage name. Examples:

`kast1D.py --stage cosmic+ -F` will run all stages from `cosmic` to `atmo`
`kast1D.py --stage flux+ -F` will run all stages from `flux` to `atmo`

Typing just `kast1D.py` will produce a list of science, standard, and calibration files and the stages they've been run through

`--showsens` option plots the sensitivity functions (blue and red sides separate)

`--showspectra` option plots all final spectra

Final reduced spectra will have filenames like `kast_<name>_<YYYYMMDD>_merge_e.fits`

# Extra stuff
Editing fits header:
http://tdc-www.harvard.edu/wcstools/edhead.html