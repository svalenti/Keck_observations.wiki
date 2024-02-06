This page is for Kast calibration and setup

Bright objects for 2/5/2024 night (check following page on DLT40 and recent object list from SNEX from the past month): \
*2023zcu \
*2024gy \
2024uj \
*2023ixf \
*2023ufx \
2023fyq (probably too faint) \
2023mut \
2023qxm \
2023vyl \
23tpl (maybe, it's in the center of the galaxy) \
2023vog \
*2023plg \
2024fa \
2024ws \

* = higher priority (DLT40-adjacent or currently in prep)

1) Start up software on VNCs (6 total: blue, red, guider, 3 spares)
2) 2nd level: set observer name
3) 1st level: set object name
- Record
- Observation number: start at 100 or 1000
- Read speed: slow
- Binning: 1x1
- Make sure shutter's open
- num row, num column, starting row, starting column
- Determine window size based on first time detection
- Exposure time
- Blue coverage set up from the beginning, can't change

- Blue side will be set for all future nights

- Red side: sline lamps and flat field lamps
- Red coverage can be changed
- Red tilt: 4753-> 5000-11500

- Hit r to get row cut on blue side
- HIt c to get column cut on red side
- 4358: strongest Hg line

- Check wavelength coverage (slit width minimum, blue 20s, red 3s throwaway exposures to check all lines are there)
- Then focus
- Then take arcs
- Right click on 3rd or spare control
- IDL
- kastfocusp
- only choose points/lines along horizontal trace, not vertical (ghosts) (just one time)
- want single peaks, astigmatism fine (stretching)
- then move collimator up or down (by 3mm), start exposure, update IDL
- (3 or 4 going up, 3 or 4 going down)

- For 2nd setup: low and high res need 2 separate focuses (and polarimetry) for red side, blue side just re-use same focus (since there's only one setup)
- Blue side: just take focus from Y FWHM fit, since astigmatism from X throws off the focus
13.28
- More strict with red side
- Can't remove points, so if there's a bad point, quit and restart kastfocusp
