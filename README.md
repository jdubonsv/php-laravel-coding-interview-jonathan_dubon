## Getting started

Requirements:
- Docker (with compose support)

After installing docker run: `cat getting_started.sh | bash` from your CLI.

### Key commands:

* Run all tests: `./vendor/bin/sail test`
* Proxy phpunit: `./vendor/bin/sail phpunit tests/Unit/ExampleTest.php`
* Proxy artisan: `./vendor/bin/sail artisan [extra args]`
* Proxy debug to artisan: `./vendor/bin/sail debug [extra args]`
* Proxy composer: `./vendor/bin/sail composer [extra args]`
* Shutdown containers: `./vendor/bin/sail stop`
* Shutdown and remove containers: `./vendor/bin/sail down`

### Having trouble?

Check the [documentation](https://laravel.com/docs/10.x#laravel-and-docker) for more info on running laravel on docker.
