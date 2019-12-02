## Function Listing
### AppContextProvider()
/**
Creates application context provider to manage state across application

@const `{[number,number]}` _latLngPair_ Coordinate pair for a selected location

@const `{string}` _inDistrict_ Location messaging; contains response from backend when valid or error messaging 
when invalid.

@const `{boolean}` _isLoading_ Loading element state.

@const `{*}` _loadedDistrictData_ District id/coordinates being processed by MapWrapper.js

@const `{string}` _selectedElectionType_ Selected election type (e.g., County Board or Mayoral)

@const `{string}` _lastSelectedElectionType_ Storage for previous query's selected type, to prevent expensive 
extra reloads of polygon data.

@returns `AppContextProvider` component

### useAppContext()
Makes AppContextProvider available for use in child function/js.