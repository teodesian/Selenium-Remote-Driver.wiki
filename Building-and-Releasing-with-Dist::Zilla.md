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