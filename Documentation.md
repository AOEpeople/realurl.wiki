# AOE Enhancements Documentation

## Reverse URL Lookup
In genreal, decoding of a speaking URL into the parameters required for rendering a page requires the URL path to be present in at least one of the caches used by RealURL. As a cache miss would lead to a 404, pages are usually crawled on a regular basis. This ensures that cache entries for crawled and linked pages are present, but might not cover "functional" or landing pages.

As the function for transforming e.g. a page title into a path segment is not bijective, there is no way to easily deduce it's id from that path segment. 

### Page Paths

### PostVar Sets
