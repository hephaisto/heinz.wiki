Configuration for the webserver usually located at `/etc/heinz/http.conf`. Full documentation of all options is available on the [Wt website](http://www.webtoolkit.eu/wt/doc/reference/html/overview.html#config_wthttpd).

If you plan to control security sensitive endpoints (e.g. doors) from the internet, you should enable ssl client certificates.

    ssl-lient-verification=required

This requires you to create your own CA. There is currently (and probably also in the future) no way to only grant certain certificates (e.g. by CN or fingerprint) access or to use password-based authentication. This is a voluntary design decision by the developer, who thinks that passwords suck ;)