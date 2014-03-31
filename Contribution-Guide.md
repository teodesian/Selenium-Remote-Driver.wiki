Thank you very much for considering contributing to this project. 

### Without Dist::Zilla

This module is managed with `Dist::Zilla`, but if you don't want or
have `Dist::Zilla`, you can still use `prove` to run the tests:

    $ prove -l
    $ prove -l t/00-load.t

For more information about contributing without `Dist:Zilla`, see the
excellent `CONTRIBUTING` documents by [dagolden] and
[karenetheridge]. Feel free to reach out on the issue tracker here
with specific S::R::D questions!

[dagolden]: https://github.com/dagolden/Dist-Zilla-PluginBundle-DAGOLDEN/tree/b91de4b729fd7edfd89944830dbea2c93bbd2521
[karenetheridge]: https://raw.githubusercontent.com/karenetheridge/Acme-LookOfDisapproval/ce76a5e66579cfe3bf64a1db7dbd4b25450e4840/CONTRIBUTING

### Code Changes

 1. Fork the repo, create a feature branch & name that feature branch
    appropriately. For e.g. if you are going to add rotation support
    for iphone, name the branch something like
    "iphone-rotation". Please do not make changes in your master
    branch. Make all your changes in the work branch & get it
    up-to-date with the upstream before you submit a pull request.
 2. Please write unit tests for the code that you're adding or
    modifying. You don't have to create new mock recordings. Also make
    sure all the unit tests pass with live server before creating a
    pull request. The first thing we will do is run against our
    existing unit tests & they need to pass, otherwise we will simply
    reject the pull request until you fix the code.
 3. Also, please update the relevant POD for the changes you're making.

### POD Changes

1. Please follow the existing structure that we use. For every method,
   please include proper **Description**, **Input**, **Output** and
   **Usage** (example code).

### Integration Tests

This module uses `LWP::Protocol::PSGI` to facilitate integration
tests. `LWP::Protocol::PSGI` overrides the LWP HTTP/HTTPS & this
allows us to "mock" the interaction with WebDriver Server. You'll need
an older version to properly generate recordings:

```bash
$ cpanm MIYAGAWA/LWP-Protocol-PSGI-0.04.tar.gz
```

In regular instances you should be running the tests against the
mocked recording, which are stored in `t/mock-recordings`. If you're
adding tests, or changing the test files, we'll need to make new
recordings. You can either set an environment variable
WD\_MOCKING\_RECORD to 1, or use the included short test-runner
script:

```bash
$ perl t/bin/generate-recordings.pl
```

This will force the unit tests to run tests against the WebDriver
server & also save the traffic (request/response) in
`t/mock-recordings`.
