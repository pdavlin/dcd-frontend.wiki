## Functional Listing
### getElectionsForDistrict()
Return a listing of elections with data pertaining to the specified district.

param `{string}` _dist_ Formatted as `[three-letter district ID]-[District #]` (e.g., `dcb-1`)

returns {Promise<import('axios').AxiosResponse>} Backend response

### getResultsForElection()
Return a listing of elections with data pertaining to the specified election.

@param `{string}` _dist_ Formatted as `[YYYY]-[three-letter district ID]-[District #]` (e.g., `2018-dcb-1`)

@returns `{Promise<import('axios').AxiosResponse>}` Backend response

### getResultsForDistrict()
Maps a list of election results retrieved from the backend into a single object for display.

@param `{string}` _dist_ Formatted as `[three-letter district ID]-[District #]` (e.g., `dcb-1`)

@returns `{[{electionDate: string, electionResults: resultsObject}]}` Election data array

### getDistrictCoordsForId()
Maps a list of district bounds retrieved from the backend into a single object for display.

@param `{string}` _dist_ Formatted as [three-letter district ID] (e.g., `dcb`)

@returns `{[{electionDate: string, electionResults: resultsObject}]}` Election data array
