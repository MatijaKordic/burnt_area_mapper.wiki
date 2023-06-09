Welcome to the burnt_area_mapper wiki!

# Future Goals
To create a package that will provide users with the possibility to:
- Download Sentinel Imagery
- Perform most common index functions (NDVI, BA, NDWI, SWM, etc.)
- Perform their own index functions by using bands. 
- Perform this on pre-existing Sentinel Imagery or download via package. 

## TBD
- Add a check to see how numpy ndarray is shaped (whether (bands, width, height) or (width, height, bands)). 
- Add a download only function. 
- Build on existing configuration tracking of sentinel imagery to allow for easy to use index operations
- Build to allow versatility when expanding from Sentinel 2 to include Landsat, etc. 
- Add functions for most common indexes. 
- Add unit tests
- Publish via PyPi
- Publich via Conda