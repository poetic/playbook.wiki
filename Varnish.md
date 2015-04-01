Varnish is a reverse-proxy cache that speeds up page load time significantly. It does so, by keeping copies of fully-rendered pages, and serving them up, instead of requiring Apache/PHP to go through Drupal's full page-build process. As such, it is only capable of caching for anonymous users.

To clear the Varnish cache for a particular site, you can use the following command:

    # varnishadm "ban req.http.host == newmarkhomes.com"