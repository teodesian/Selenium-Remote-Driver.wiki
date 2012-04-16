The [dist-zilla branch](https://github.com/aivaturi/Selenium-Remote-Driver/tree/dist-zilla) contains code for building and testing Selenium::Remote::Driver using [Dist::Zilla](http://dzil.org/).

The _dist.ini_ file contains Dist::Zilla's configuration details.

Please send questions about this document to Tom Hukins <tom@eborcom.com>.  Please edit this page if you can improve it.

# Preparing to use Dist::Zilla

`cpan -i Dist::Zilla Dist::Zilla::Plugin::Git`

# Building using Dist::Zilla

## Testing

`dzil test`

## Installing

`dzil install`

# Releasing using Dist::Zilla

Edit your [_$HOME/.dzil/config.ini_ file](http://dzil.org/tutorial/initial-setup.html) to contain your details.

`dzil build` creates a tarball for uploading to CPAN, but does not run the distribution's tests or tag the repository.  `dzil release` will automatically release to CPAN and tag the git repository, prompting for confirmation before doing so.  To automatically upload to CPAN, follow the instructions in [Dist::Zilla::Plugin::UploadToCPAN](https://metacpan.org/module/Dist::Zilla::Plugin::UploadToCPAN).

Before releasing to CPAN, remember to increment the version number in _dist.ini_ and add to the _Changes_ file.

## Future Release Plans

Investigate whether Dist::Zilla::Plugin::Github might make releasing easier.