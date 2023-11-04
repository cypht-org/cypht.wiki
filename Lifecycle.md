Cypht has two active branches:
* Dev: Master from https://github.com/cypht-org/cypht/commits/master
* For stable releases, we'll use a cycle like this: 1.4.0, 1.4.1, 1.5.0, 1.5.1, 1.6.0, etc.

About the process:
* We follow the general principles of https://semver.org/
* All commits start in master, and bug fixes can be backported to the stable branch.
* Releases to the stable branch can happen any time (1.4.1, 1.4.2, ...).
* Every 4 to 8 months, a new branch is created from master and it becomes the new stable branch. The previous stable branch is no longer supported.


Medium term:
* Cypht is the webmail used for [Tiki Wiki CMS Groupware](https://tiki.org). Part of the Tiki community is [actively involved in Cypht development](https://unencumberedbyfacts.com/2023/06/14/cypht-rebooted/). While Cypht remains an independent project, it is to be expected that Tiki will influence Cypht for future development. For example:
  * The [Cypht license has been aligned to be the same as Tiki](https://github.com/cypht-org/cypht/issues/333), to facilitate integration and code sharing. It was GPL and became LGPL.
  * In the future, we'll likely implement some [long term support LTS versions like Tiki](https://tiki.org/Tiki-Versions).
  * We'll converge the [dependencies](https://github.com/cypht-org/cypht/blob/master/composer.json#L25)

Historical information: Until 2023, Cypht mostly had just a master branch which was kept quite stable, and infrequent stable releases were made from this, like 1.3.0. But these branches didn't really live / receive bug fixes. 
