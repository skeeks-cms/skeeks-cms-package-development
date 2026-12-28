# Third-party dependencies of shared packages

## Browser asset repository and file contracts

`skeeks/yii2-sx` supplies Underscore through `npm-asset/underscore: ^1.13.8`
and its `Undescore` compatibility class publishes `@npm/underscore/underscore-min.js`.
Keep the class name for existing `Core` and project consumers. The UMD build
provides the global `_` required by the SkeekS browser runtime; ESM and Node
builds are not substitutes for a normal script tag. In npm 1.13.8,
`underscore-min.js` and `underscore-umd-min.js` are byte-identical; retain the
historical filename instead of changing consuming script conventions.

When changing an asset dependency, verify the versions returned by the actual
Composer repository with `show --available --no-cache`, not `show --all`:
the latter also includes installed versions which the repository may no longer
offer. A GitHub tag alone does not prove Composer availability. Verify the
archive's browser filename and the resolved AssetBundle graph as well as the
version constraint. The Bower Underscore feed was verified to offer only up to
1.13.0 while the npm feed offered 1.13.8; the Bower 1.13.0 archive lacked the
historical `underscore-min.js` file and broke the shared runtime after update.

## Advisory blocking

Composer 2.9+ refuses, by default (`policy.advisories.block`), to select any
package version covered by a security advisory during `composer update`.
`--no-audit` and `-W` do not lift it; `composer install` from an existing lock
still works. A shared package whose constraint allows only affected versions
therefore breaks dependency resolution on every site that installs it,
including the site self-update flows driven by `cms-hosting`.

Rules for `skeeks/*` packages:

- Every third-party constraint must allow at least one version without
  advisories. Raise the lower bound to the first fixed release
  (for example `"phpseclib/phpseclib": "^3.0.57"`).
- Check transitive pins too: an abandoned wrapper that pins an old major
  blocks resolution as surely as a direct requirement. Prefer replacing a
  thin, unmaintained wrapper with a small helper in the owning package over
  keeping the wrapper.
- Verify on a copy of a consuming project's lock: partial
  `composer update <changed packages>` plus `composer audit --locked`
  must report no advisories. If the advisories API is unreachable Composer
  only warns and the check proves nothing; retry until data is fetched.
- Keep the production lock rule of the consuming project: update only the
  changed packages from the production lock, never a full `composer update`.

Example: `skeeks/cms-hosting` 2.6.9 replaced phpseclib 2 and
`hguenot/yii2-gsftp` (pinned `~2.0`) with phpseclib 3 helpers; its
`SSH-CLIENT.md` owns the SSH details.

## A stand runs unreleased neighbours

A local stand links every `skeeks/*` package to the shared vendor, so it
runs the working copies of neighbouring packages, released or not. Code that
uses something a neighbour has only in its working copy passes every stand
check and fails in production. Verified 2026-10-24: `cms-communication`
1.15.0 rendered `BackendIcon::render('inbox')`, an icon added to
`cms-backend` after its 2.1.1.22 release; production (2.1.1.22) answered 500
on "Чаты" (`Unknown backend icon: inbox`), fixed in 1.15.1.

Before a release, check the new uses of a neighbour (icons, widgets, methods,
CSS tokens) against its last tag, e.g. `git -C <neighbour> show
<tag>:src/helpers/BackendIcon.php`; use what is released, or release the
neighbour first and raise the requirement.

## Dependency download caches

A shared archive cache must stay inside an existing trust boundary and keep
consumer credentials and repository settings separate. Composer can overwrite
or remove its cache entries before verification finishes: never expose a shared
store inode to Composer through a writable directory, hard link or symlink.
Use private writable copies and publish fully checked archives only after a
successful command. Cache failures must preserve the original update outcome.
The verified hosting implementation, limits and operational rollout belong to
`skeeks/cms-hosting/COMPOSER-CACHE.md`, not to a project-specific downloader.
## Requirements of a catalog solution

A solution of the skeeks-platform.ru catalog is installed into an existing
site as a partial update: `composer update <solution>` with the new
requirement, every locked package kept at its locked version (hosting
«Решения», `cms-hosting/SITE-SOLUTIONS.md`). Verified 2026-12-17 with
Composer 2.4.4 and 2.11.3: Composer then picks the newest release of the
solution whose released `require` is met by the site's locked versions; when
none is, the installation is refused and the site must be updated first. A
`require` of a core package (`skeeks/cms`, `cms-shop`, `cms-backend`) above
what a site has locked therefore blocks installation there until the site is
updated. Raise such a requirement only for what the solution really uses; the
released `require` on Packagist is what counts, not the default branch.

## Removing a solution's code from a site

The hosting card removes only code: the requirement and the package with the
locked packages nothing else needs (`composer update <solution>` after the
requirement is dropped; verified 2026-12-17 with Composer 2.4.4 and 2.11.3 — a
dependency another package still needs stays locked). What a package must
expect, verified in the sources:

- Its whole configuration contribution (components, modules, bootstrap, job
  types, `cmsAgent.jobs`, migration paths, admin menu) disappears with it:
  `yiisoft/config` rebuilds the merge plan, `yii2-composer` drops the
  extension. Site code that names the package's classes (a theme view calling
  its widget) is what breaks; the card refuses the removal when it finds the
  package namespace in the site's own PHP files.
- Its data stays: tables, migration history, `cms_component_settings`,
  content types and sections it created, storage files, queue messages.
  A tree section whose `view_file` lived in the package answers 500.
- `cmsAgent/init` never deletes schedule rows; a `job:<code>` row of a removed
  job type logs an error every interval. The card switches such rows off
  (`is_active=0`, never deleted) and switches them on when the solution is
  installed again. Reinstallation must therefore work with the package's old
  tables and rows in place (idempotent installers and migrations already in
  history).

## One key of params in one file

`yiisoft/config` merges arrays of a params group from several files of the project, but the same scalar key in two of them (`config/common/params.php` and a server file such as
`params-prod.php`, or a file it includes) is not «the later one wins»: it stops the assembly with «Duplicate key … while building "params-web-prod"», and the whole site is down.
So a value given in the repository is not repeated on the server; a package that lets a server differ reads another key for that and says which one is above (verified 2026-12-28
on the assembly of skeeks.com with `ENV=prod`; `skeeksSite.price` and `cmsAi.client.siteOrder.price` of `cms-skeeks-site`).
