# Running parallel builds across multiple machines

Use the `--only-group` feature if you want parallel_tests to handle grouping your tests, but need to run your tests across multiple machines. Using this option, parallel_tests will group your tests (based on filesize) into the number of groups you specify with the `-n` option, but will only run the group specified with the `only-group` option. Files are grouped by filesize to ensure the grouping is consistent across different machines. 

For example, let's say you have access to many small machines (read: single core) to run your testing suite.   It doesn't make sense to run the tests in parallel on one machine, since it probably wont speed up much given the single core. Travis recommends using 2 processes for their 1.5 cores per box.  In this scenario you can use the `--only-group` option to run the tests in parallel across a number of machines. So each machine would run a slightly different command:

Machine one:
```bash
parallel_test test -n 6 --only-group 1,2
```

Machine two:
```bash
parallel_test test -n 6 --only-group 3,4
```

Machine three:
```bash
parallel_test test -n 6 --only-group 5,6
```

Of course it's up to you to collect and aggregate the results of the tests at this point. 

Note that enabling the `--only-group` option means that EVERY group is treated as being the first parallel test (and TEST_ENV_NUMBER is blank). This is because if you're running the tests on separate machines, there's no need to configure a database, etc. for every test group. 

## Travis CI Support

The `--only-group` option makes it extremely easy to parallelize your builds on Travis CI. Simply specify your matrix and script like so (example with rspec):

```yaml
...
env:
  - "TEST_GROUP=1"
  - "TEST_GROUP=2"
  - "TEST_GROUP=3"
  - "TEST_GROUP=4"
  - "TEST_GROUP=5"
  - "TEST_GROUP=6"

script:
  - bundle exec parallel_test spec/ -n 6 --only-group $TEST_GROUP --group-by filesize --type rspec
```

Now parallel_tests will take care of grouping your tests for you, and run one group per build worker.
You can also specify multiple groups per worker to execute 2 processes on travis at once (workers have ~1.5 cpus) with `TEST_GROUP=1,2`

for more details and code-coverage + runtime-logging [Big and Fast Tests: Taking our Travis build from 4 hours to 13 minutes](https://web.archive.org/web/20160402185609/https://developer.zendesk.com/blog/big-and-fast-tests-taking-our-travis-build-from-4-hours-to-13-minutes)


## GitLab CI Example


Leveraging GitLab-CI's [`parallel`](https://docs.gitlab.com/ee/ci/yaml/#parallel) feature, introducing an advanced parallel_tests/rspec setup can be fairly straight forward.

`.gitlab-ci.yml` file:

```yaml
parallel_tests:
  parallel: 8
  variables:
    PARALLEL_STEPS: 2
  image: ruby
  stage: test
  services:
    - name: postgres:13
      alias: postgresql
  script:
    - |
      set -x
      # steps
      s="${PARALLEL_STEPS:-2}"
      # index, adjusted start at 0
      i="$((${CI_NODE_INDEX:-1}-1))"
      range="$(seq -s, $(($s*$i+1)) 1 $(($s*$i+$s)))"

      # TOTAL_JOBS = "amount of parallel jobs" times "steps"
      TOTAL_JOBS="$(( ${CI_NODE_TOTAL:-${s}} * ${s}  ))"

      rake parallel:create["${s}"]
      rake parallel:rake[db:structure:load,"${s}"]
      rake parallel:seed["${s}"]
      export DB_SEED_ALREADY_DONE=1

      rake parallel:rake[sphinx:parallel_setup,"${s}"]

      parallel_rspec -n "${TOTAL_JOBS}" --only-group "${range}" "${SPECS[@]}"
```