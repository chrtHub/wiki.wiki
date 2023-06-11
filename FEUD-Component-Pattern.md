## FEUD Component Pattern

### Fetching, Error, Updating, Data
* Component With Fallback
  * Component 
  * Return options:
    * Updating data
    * Fetching data
    * Error → fallback
    * Data
      * Different components based on the data, e.g. user has no subscriptions or user has existing subscription
  * Fallback
    * Standard "Server Not Available" message
    * Custom message
* CustomContext
* Util functions - pass them accessToken and CustomContext
* If using an error boundary, it's appropriate to fetch data twice:
  * 1. High up in the tree, toasting the error if desired
  * 2. Within the component that will show the error boundary