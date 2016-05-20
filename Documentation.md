# AOE Enhancements Documentation

## Reverse URL Lookup
In genreal, decoding of a speaking URL into the parameters required for rendering a page requires the URL path to be present in at least one of the caches used by RealURL. As a cache miss would lead to a 404, pages are usually crawled on a regular basis. This ensures that cache entries for crawled and linked pages are present, but might not cover "functional" or landing pages.

As the function for transforming e.g. a page title into a path segment is not bijective, there is no way to easily deduce it's id from that path segment. Thus, no "real" reverse lookup happens when trying to resolve an uncached URL path. But under the assumption that _no duplicate URL paths exists in a page tree_, there is a high probability to find the "right" page for a speaking URL.

### Page Paths
Reverse lookup of page paths is only supported for the default language (L=0) at the moment and tries to find a matching page by

1. Finding all pages potentially matching the last part of the URL path by executing a wildcard search on the "pages" table
2. Reducing the result set by verifying that the possible target page is part of the request domain's page tree
3. Generating the full URL path for the potential target pages and checking if it matches the given path

Additional database queries introduced by this feature (worst case):

Let P the number of potentially matching pages, R the median rootline depth.

1 + P * R + P * R => 2 * P * R

### PostVar Sets
