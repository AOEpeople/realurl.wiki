# AOE Enhancements Documentation

## Reverse URL Lookup
In genreal, decoding of a speaking URL into the parameters required for rendering a page requires the URL path to be present in at least one of the caches used by RealURL. As a cache miss would lead to a 404, pages are usually crawled on a regular basis. This ensures that cache entries for crawled and linked pages are present, but might not cover "functional" or landing pages.

As the function for transforming e.g. a page title into a path segment is not bijective, there is no way to easily deduce an entity id from a path segment. Thus, no "real" reverse lookup happens when trying to resolve an uncached URL path. But under the assumption that _no duplicate URL paths exists in a page tree_, there is a high probability to find the "right" page for a speaking URL.

### Page Paths
Reverse lookup of page paths is only supported for the default language (L=0) at the moment and tries to find a matching page by

1. Finding all pages potentially matching the last part of the URL path by executing a wildcard search on the "pages" table
2. Reducing the result set by verifying that the possible target page is part of the request domain's page tree
3. Generating the full URL path for the potential target pages and checking if it matches the given path
4. Returning the first match

Additional database queries required by this feature (worst case): 1 + P * D + P * D => 2 * P * D

With P the number of potentially matching pages, D the median rootline depth.

### PostVar Sets
Reverse lookup for (fixed) PostVar sets requires the page path to the target page being already generated. Lookup happens by

1. Retrieving all records for the given PostVar from the database
2. Iterating over the result set and matching the generated path segment for each record against the given PostVar
3. Returning the first match

Additional database queries required by this feature (worst case): 1 + R => R

With R the number of records.