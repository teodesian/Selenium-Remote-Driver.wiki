# Setup 

The driver for PhantomJS, [`GhostDriver`][1], is built in to PhantomJS already; if you have PhantomJS, you have GhostDriver. 

To run your existing Selenium::Remote::Driver test suite against PhantomJS, you have a few options:

1. If you still want access to other browsers _AND_ PhantomJS, you can set the `phantomjs.binary.path` and tell the Selenium server about it. This is analogous to the steps for Chromedriver and IEDriver; you can even include all three options at once to have a server with access to all of the browsers.

    ```bash
    $ java -jar selenium-server-standalone-2.35.0.jar -Dphantomjs.binary.path=/usr/local/bin/phantomjs
    ```

2. Instead of running the Selenium Server on port 4444, you can fire up PhantomJS in webdriver mode:

    ```bash
    $ phantomjs --webdriver=4444
    ```

Performing either of these will give you access to PhantomJS from your existing automation suite. When specifying your capabilities, use "phantomjs":

   ```perl
    my $driver =  Selenium::Remote::Driver->new("browser_name" => "phantomjs");
   ```

# Caveats

Among other things, PhantomJS has known issues with some HTTPS/SSL pages, and it chokes on javascript alerts/prompts/confirmation dialogue boxes. These and other sticking points may arise when trying to run a test that was not intended for a headless browser.

As the option `accept_ssl_certs` from the Webdriver Protocol is not supported, you can achieve the same behaviour, by setting an option on the commandline.

   ```bash
   $ phantomjs --ignore-ssl-errors=true --webdriver=4444
   ```

[1]: https://github.com/detro/ghostdriver