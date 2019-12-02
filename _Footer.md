# AddressForm()
Component description: Renders an interactive form for entering an address and displaying lookup results.

## Function Listing

### submitNewAddress()

Submits new address info to backend service for geolocation, and awaits results for display.

Sets loading state in UI, organizes information, and sends to backend if needed. 

@param `{*}` _event_ emitted from DOM on form submission

@todo incorporate election data fetching from backend

### newSearch()

Resets form to initial state.