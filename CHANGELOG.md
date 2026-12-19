## {{ UNRELEASED_VERSION }} - [{{ UNRELEASED_DATE }}]({{ UNRELEASED_LINK }})

## v1.12.5 - [December 19, 2026](https://github.com/lando/symfony/releases/tag/v1.12.5)

* Updated to [@lando/php@1.13.1](https://github.com/lando/php/releases/tag/v1.13.1) to fix MariaDB 11 client `ERROR 2026` TLS errors when tools pass `--defaults-file`

## v1.12.4 - [December 19, 2026](https://github.com/lando/symfony/releases/tag/v1.12.4)

* Updated to [@lando/redis@1.4.0](https://github.com/lando/redis/releases/tag/v1.4.0) for Redis 8.4/8.6 support

## v1.12.3 - [December 12, 2026](https://github.com/lando/symfony/releases/tag/v1.12.3)

* Fixed Symfony CLI installation by using the installer's explicit install directory.
* Updated to [@lando/redis@1.3.0](https://github.com/lando/redis/releases/tag/v1.3.0) to support Redis 7.2, 7.4 and 8.x and change the default for `cache: redis` from 5 to 7.4
* Updated to [@lando/php@1.13.0](https://github.com/lando/php/releases/tag/v1.13.0) to enable `mod_headers` and `mod_expires` by default on Apache and fix Xdebug log permissions after root builds
* Fixed Composer installation and MariaDB 11.4/11.8 `mysqldump` warnings with the bundled PHP plugin
* Updated the bundled [@lando/nginx@1.6.0](https://github.com/lando/nginx/releases/tag/v1.6.0) so Nginx workers can serve PHP-generated files
* Fixed MySQL 8.2+ startup failure by replacing removed `expire_logs_days` with `binlog_expire_logs_seconds` [#88](https://github.com/lando/symfony/issues/88)
* Fixed `mysql:8` startup failure by using the MySQL 8 config instead of the 5.7 config
* Updated to [@lando/mysql@1.6.1](https://github.com/lando/mysql/releases/tag/v1.6.1)
* Updated to [@lando/postgres@1.6.1](https://github.com/lando/postgres/releases/tag/v1.6.1)

## v1.12.2 - [March 2, 2026](https://github.com/lando/symfony/releases/tag/v1.12.2)

* Removed `--ansi` flag from composer tooling command to prevent escape codes in redirected output
* Fixed MySQL 8.4 startup failure by removing hardcoded `mysql_native_password` authentication [lando/mysql#69](https://github.com/lando/mysql/issues/69)

## v1.12.1 - [February 20, 2026](https://github.com/lando/symfony/releases/tag/v1.12.1)

* Updated to [@lando/php@^1.11.1](https://github.com/lando/php/releases/tag/v1.11.1) for PHP 8.5 and MySQL client fixes
* Updated to [@lando/mariadb@1.8.0](https://github.com/lando/mariadb/releases/tag/v1.8.0)
* Updated to [@lando/argv@1.2.0](https://github.com/lando/argv/releases/tag/v1.2.0)
* Updated to [@lando/postgres@1.6.0](https://github.com/lando/postgres/releases/tag/v1.6.0)

## v1.11.0 - [September 3, 2025](https://github.com/lando/symfony/releases/tag/v1.11.0)

* Switched images to [bitnamilegacy](https://github.com/bitnami/containers/issues/83267) namespace
* Updated to [@lando/mariadb@1.7.0](https://github.com/lando/mariadb/releases/tag/v1.7.0)
* Updated to [@lando/memcached@1.4.2](https://github.com/lando/mongo/releases/tag/v1.4.2)
* Updated to [@lando/mysql@1.6.0](https://github.com/lando/mysql/releases/tag/v1.6.0)
* Updated to [@lando/php@1.8.0](https://github.com/lando/php/releases/tag/v1.8.0)
* Updated to [@lando/postgres@1.5.0](https://github.com/lando/postgres/releases/tag/v1.5.0)
* Updated default `nginx` version to `1.29`

## v1.10.0 - [May 12, 2025](https://github.com/lando/symfony/releases/tag/v1.10.0)

* Added Symfony CLI to the `appserver` service, accessible via `lando symfony`.
* Updated to [@lando/php@1.7.1](https://github.com/lando/php/releases/tag/v1.7.1).

## v1.9.0 - [December 9, 2024](https://github.com/lando/symfony/releases/tag/v1.9.0)

* Optimized for `midcore`
* Removed unneeded dep `@lando/apache`
* Updated to [@lando/mariadb@1.6.3](https://github.com/lando/mariadb/releases/tag/v1.6.3).
* Updated to [@lando/memcached@1.3.3](https://github.com/lando/mariadb/memcached/tag/v1.3.3).
* Updated to [@lando/mssql@1.4.3](https://github.com/lando/mssql/releases/tag/v1.4.3).
* Updated to [@lando/mysql@1.4.4](https://github.com/lando/mysql/releases/tag/v1.4.4).
* Updated to [@lando/php@1.6.3](https://github.com/lando/php/releases/tag/v1.6.3).
* Updated to [@lando/postgres@1.4.4](https://github.com/lando/postgres/releases/tag/v1.4.4).
* Updated to [@lando/redis@1.2.3](https://github.com/lando/redis/releases/tag/v1.2.3).

## v1.8.3 - [December 6, 2024](https://github.com/lando/symfony/releases/tag/v1.8.3)

* Updated the version index.md to get Docuverse page to build correctly.

## v1.8.2 - [December 4, 2024](https://github.com/lando/symfony/releases/tag/v1.8.2)

* Updated to [@lando/vitepress-theme-default-plus@v1.1.0-beta.24](https://github.com/lando/vitepress-theme-default-plus/releases/tag/v1.1.0-beta.24).

## v1.8.1 - [November 4, 2024](https://github.com/lando/symfony/releases/tag/v1.8.1)

* Updated to [@lando/vitepress-theme-default-plus@v1.1.0-beta.18](https://github.com/lando/vitepress-theme-default-plus/releases/tag/v1.1.0-beta.18).

## v1.8.0 - [October 25, 2024](https://github.com/lando/symfony/releases/tag/v1.8.0)

* Updated release process to generate an edge release when stable releases are created.

  * Removed unnecessary dependency lando/nginx.

## v1.7.0 - [October 18, 2024](https://github.com/lando/symfony/releases/tag/v1.7.0)

* Updated lando/php to v1.5.0..
* Updated lando/mariadb to v1.5.0.
* Updated lando/mysql to v1.3.0.

## v1.6.1 - [September 6, 2024](https://github.com/lando/symfony/releases/tag/v1.6.1)

## Bug Fixes

* Fixed bug causing default `proxy` settings to be clobbered by user specified ones

## Internal

* Updated DevOps to use new `lando exec`
* Updated `ubuntu` test runners to `24.04`

## v1.6.0 - [May 31, 2024](https://github.com/lando/symfony/releases/tag/v1.6.0)

* Use mysql command for MariaDB 10.3.x and below [#52](https://github.com/lando/symfony/issues/52)

## v1.5.0 - [March 8, 2024](https://github.com/lando/symfony/releases/tag/v1.5.0)

* Updated to latest database services.

## v1.4.1 - [March 4, 2024](https://github.com/lando/symfony/releases/tag/v1.4.1)

### Fixes

* Improved `database` selection for purposes of `config` loading, fixes some `database` bootup issues when the `database` type is overridden downstream

## v1.4.0 - [February 22, 2024](https://github.com/lando/symfony/releases/tag/v1.4.0)

### Fixes

* Fixed `CRITICAL` issue with default config files not loading correctly.

## v1.3.0 - [February 21, 2024](https://github.com/lando/symfony/releases/tag/v1.3.0)

* Updated memcached plugin to [v1.1.0](https://github.com/lando/memcached/releases/tag/v1.1.0).
* Added testing of memcached.
* Fixed issue with proxy URLs not showing up.

## v1.2.0 - [February 19, 2024](https://github.com/lando/symfony/releases/tag/v1.2.0)

* Included ability to specify `database: mssql` in the `config` section to maintain backwards compatibility. [@lando/mssql#31](https://github.com/lando/mssql/issues/31)
* Updated dependencies.

## v1.1.0 - [February 19, 2024](https://github.com/lando/symfony/releases/tag/v1.1.0)

* Fixed issue with @lando/memcached path being in an unexpected location. [#38](https://github.com/lando/symfony/issues/38)

## v1.0.0 - [December 13, 2023](https://github.com/lando/symfony/releases/tag/v1.0.0)

* Dialed fully for `lando update`

## v0.9.0 - [July 3, 2023](https://github.com/lando/symfony/releases/tag/v0.9.0)

* Removed bundle-dependencies and version-bump-prompt from plugin.
* Updated package to use prepare-release-action.
* Updated documentation to reflect new release process.

## v0.8.0 - [February 26, 2022](https://github.com/lando/symfony/releases/tag/v0.8.0)

* Add compatibility for MySQL 8.x [lando/lando#1426](https://github.com/lando/lando/issues/1462)

## v0.7.0 - [December 12, 2022](https://github.com/lando/symfony/releases/tag/v0.7.0)

* Added bundle-dependencies to release process.
* Fixed bug in plugin dogfooding test.

## v0.6.0 - [September 7, 2022](https://github.com/lando/symfony/releases/tag/v0.6.0)

* HYPERDRIVED

## v0.5.0 - [January 10, 2022](https://github.com/lando/symfony/releases/tag/v0.5.0)

Lando is **free** and **open source** software that relies on contributions from developers like you! If you like Lando then help us spend more time making, updating and supporting it by [contributing](https://github.com/sponsors/lando).

* Initial Release
