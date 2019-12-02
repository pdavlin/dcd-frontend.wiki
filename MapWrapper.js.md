# MapWrapper
Description: Returns a UI component for Google Maps for display.

@returns {JSX.Element} Map UI Component

## Function Listing

### createMapOptions()
Loads default display settings into Google Maps instance.

@param `{*}` _maps_ Google Maps API interface object

@returns `void`

### addMarker()
Adds a marker on the map in Google Maps UI, using maps API to send a request.

@param `{[number, number]}` _latLngPair_ Google Maps coordinates for a user-specified location.

@returns `void`

### findPointIfIndistrictLayer()
Check loaded polygon layer to determine whether selected coordinates exist inside election districts.

@param `{*}` _maps_ Google Maps API interface object

@param `{[number, number]}` _latLngPair_ Google Maps coordinates for a user-specified location. 

@returns `void`

### loadPolygonsIntoDistrictData()
Loads initial polygon set from COUNTY_BOARD constant into map instance.

@param `{*}` _map_ Google Maps map instance

@param `{*}` _maps_ Google Maps API interface object

@returns `void`
