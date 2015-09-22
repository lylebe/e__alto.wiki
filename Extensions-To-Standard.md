### Finegrain Searches

e_alto supports Constraints for both Costmap and Endpoint Cost Services.  For both services, a new constraint, **fingegrain**, can be used.  

When used in the Costmap service it currently has no effect.  This will be updated when the _origin_ properties are added.

For the Endpoint Cost Service the search for endpoint costs will NOT look to Costmaps which are known to be coarse grain measurements.  This can be upgraded when _origin_ support is added.### 