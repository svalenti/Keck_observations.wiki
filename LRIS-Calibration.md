# LRIS Calibration Exposures

## Grating Angle (We usually do not do this anymore!):
* Use Hg, Ne, Ar, Cd, Zn, Kr, Xe lamps for checking wavelength on Red detector
* Set WAVELEN = 7770
* Want Ne 5852 @ x = 420 (approximately)

## Limiting CCD Window 
* Red side: In Xpose --> CMD --> Window CCD readout longslit
* Blue side: In Xpose --> CMD --> Window full frame mosaic (1x1)

## Arcs
* Use Hg, Ne, Ar, Cd, Zn, Kr, Xe lamps
* Take 2 arcs at 3 seconds
* Take 2 arcs at 1 second

## Dome Flats
* Dome Flats
* Take 10 blues flats at 150 seconds (yields a peak of ~5000 counts)
* Take 10 red flats at 35 seconds (yields a peak of ~ 55500 counts) [probably increase the exposure time to 45 -- 50 seconds]
* If possible take a set of flats for each slit you may use
## Internal flats (if needed, eg telescope locked)
* Take 10 b and r flats (exposures of 30, ~20000 counts)
* Take 10 r flats (exposures of 2 sec, ~40000 counts)

* Internal Flats (in case the SA tells you there is something wrong with the Dome)
* Take 10 blues flats between 10-30 seconds (whichever yields a peak of ~25000-40000 counts and doesn't go over the 65000 count limit)
* Take 10 red flats at 2-3 seconds (yields a peak of ~ 40000-55500 counts) [probably increase the exposure time to 45 -- 50 seconds]
* If possible take a set of flats for each slit (usually longslit_1.0 and longslit_1.5) you may use