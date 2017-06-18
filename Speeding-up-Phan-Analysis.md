This article contains advice on how to speed up Phan analysis steps.

1. [ ] Make sure nothing is slowing down the PHP interpreter (e.g. xdebug)
2. [ ] Avoid using known slow Phan configuration operations for CI for large projects (including project dependencies). You can periodically run them manually.
3. [ ] **Reduce the number of files phan parses.** Phan ignores any autoloading configuration that is set up. It unconditionally parses all files and directories listed in the parsed file and directory list.
4. [ ] Run Phan analysis with multiple processes


## 1. PHP Configuration Options

1. Disable xdebug before running Phan (Around 10 times slower)
   `php -m` will include xdebug if xdebug is still enabled.
2. Run `php --version`. Normally, you should see (NTS), not (ZTS DEBUG) or (NTS DEBUG), but if you build PHP yourself (e.g. for module development), it may have been built with `--enable-debug`.
   php built with `--enable-debug` (DEBUG) is around 2 times slower.
   Point phan 
   
## 2. Avoid Using Slow Phan Configuration Options

These configuration options should be changed to the below values in your project's `.phan/config.php`. (For the settings with a value of false, omitting them would do the same thing)

```php
    // Backwards Compatibility Checking (Disable this if the application no longer supports php 5, or use a different tool. Phan's checks are currently slow)
    // Set it to false or omit it.
    'backward_compatibility_checks' => false,

    // A regular expression to match files to be excluded
    // from parsing and analysis and will not be read at all.
    //
    // This is useful for excluding groups of test or example
    // directories/files, unanalyzable files, or files that
    // can't be removed for whatever reason.
    // (e.g. '@Test\.php$@', or '@vendor/.*/(tests|Tests)/@')
    // 
    'exclude_file_regex' => '@^vendor/.*/(tests|Tests)/@',

    // This hasn't been optimized yet.
    // Set it to false or omit it.
    'simplify_ast' => false,
    
    // This is somewhat slow and doesn't work with multiple processes.
    // Set it to false or omit it.
    'dead_code_detection' => false,
```

3. Reduce the Number of Files Phan Parses.**

Phan ignores any autoloading configuration that is set up. It unconditionally parses all files and directories listed in the parsed file and directory list.

For example, if your project's .phan/config have config options similar to the below settings:

```php
    'directory_list' => [
        'src',
        'tests',  // This includes more files than needed, and tests may have high false positives rates
        'vendor',   // This includes more files than needed. Only include direct dependencies
        'path/to/NonComposerThirdPartyProjects',
    ],
    "exclude_analysis_directory_list" => [
        'vendor/'
        'tests/'
        'path/to/NonComposerThirdPartyProjects',
    ],
```

Then it would be faster to change it to the below (may require some tweaking):

```php
    'directory_list' => [
        'src',
        'tests/ClassesUsedBySrc/',  // If the tests pass, you probably don't need Phan
        // You can parse fewer files if you list only direct dependencies (exclude as many devDependencies as possible). (And maybe dependencies of those dependencies, to fix any Phan issues that show up
        // Additionally, it's faster to avoid parsing tests, examples, and 
        'vendorName/directDependencyProject1/src',
        'vendorName/directDependencyProject2/library',
        'vendorName/directDependencyProject3/src/ProjectName',
        'path/to/NonComposerThirdPartyProjects/project1/src',
        'path/to/NonComposerThirdPartyProjects/project2/src',
    ],
    // No change here
    "exclude_analysis_directory_list" => [
        'vendor/'
        'tests/'
        'path/to/NonComposerThirdPartyProjects',
    ],

    // A regular expression to match files to be excluded
    // from parsing and analysis and will not be read at all.
    //
    // This is useful for excluding groups of test or example
    // directories/files, unanalyzable files, or files that
    // can't be removed for whatever reason.
    // (e.g. '@Test\.php$@', or '@vendor/.*/(tests|Tests)/@')
    'exclude_file_regex' => '@^(vendor|path/to/NonComposerThirdPartyProjects)/.*/(tests|Tests|doc|examples)/@',
```

