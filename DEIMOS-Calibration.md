# Set-up
---------------
* Filter: GG455 Blocking Filter   
* Grating: 600zd   
* Central wavelength: 7000

# Focus
-------------
* Do focus calibration and analysis
* Set filter to R (this is what the focus is done in)
* Set focus value while filter is R. DEIMOS automatically changes the focus when different filters are used (you don't have to worry about this)

# Arcs
--------------
* pypeit assumes all lamps are on. We should try that in Sept
* Ne Ar Kr Xe   1s red side - this worked in August, but doesn't cover the shortest blue wavelengths
* Cd Zn Hg      3s blue side
* Cd Zn         12s blue side

* Update: We should do arcs with all lamps on. 2x1s and 2x3s

# Flats
-------------
* Dome Flats - 3x4s
* If you want to use a different slit make sure flats and arcs are not saturated or too weak in that slit