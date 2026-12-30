# Upgrading

Notes for moving an existing deployment to a newer version; for a fresh install and the regular update flow, see [README.md](README.md).

## Upgrading from Fess 15.10 to 15.11

The `main` branch of this repository now follows the in-development build of Fess 15.11.
**To stay on Fess 15.10, use the `15.10.x` branch** (`git fetch && git checkout 15.10.x`).

`compose.yaml` now uses the `snapshot` image, and `bin/setup.sh` fetches the theme from the `main`
branch of fess-themes; follow [Update](README.md#update). If you pin a Fess image in
`compose.override.yaml`, change or remove that pin, and replace your plugins with their
15.11.0-SNAPSHOT versions (see [Plugins](README.md#plugins)).

**Delete the old plugin jars** from `data/fess/usr/share/fess/app/WEB-INF/plugin`
before you start the new Fess (on Linux, with `sudo`). The directory is kept when
the container is recreated, and Fess loads every jar in it. A current `snapshot`
image removes the other versions of a plugin it installs from `FESS_PLUGINS`, but
an older image adds the new jar beside the old one, and no image removes a jar you
put there for a plugin that is not listed. When both versions stay, the old classes
can win: with `fess-ds-git`, files added or changed in a repository are then not
indexed, while the crawl job still reports success.

**The default admin password has to be changed.** While `admin` still has the
password `admin`, Fess 15.11 asks for a new one at login and allows nothing else
until you set one. A script that logs in with the default password has to change it
first; calls with an access token are not affected.

A snapshot build is not a release: back up the data before you move an existing environment to it.
See the [Fess UPGRADING.md](https://github.com/codelibs/fess/blob/main/UPGRADING.md) for what changes in 15.11.

## Upgrading from Fess 15.9

On the `15.10.x` branch, `compose.yaml` pins Fess 15.10.0 and `bin/setup.sh` fetches the theme from
the `15.10.x` branch of fess-themes. On `main`, which follows 15.11, read the section above as well.
Follow [Update](README.md#update). If you pin a Fess image in `compose.override.yaml`, change or
remove that pin, and replace your plugins with the versions that match Fess (see
[Plugins](README.md#plugins)).

These changes of Fess 15.10 show up in a documentation site; for the details, see the
[Fess UPGRADING.md](https://github.com/codelibs/fess/blob/fess-15.10.0/UPGRADING.md).

* A search word without quotes of four or more characters now also matches
  similar words, whatever its case, so the hit count, the label counts and the
  number of pages can be higher than on 15.9, and a `-word` exclusion removes
  the similar words too. Put the word in double quotes for an exact match.
* A document that Fess takes for a zip bomb is listed under Admin > Failure URL
  (`Suspected zip bomb`) instead of being indexed without its content. A
  document is taken for one when its extracted text is longer than
  10,000,000 characters and more than 100 times longer than the file it came
  from, so an ordinary large text archive or office document is indexed again.
  Very long extracted text is cut at a size limit, with a WARN in the crawler
  log; see the Fess UPGRADING.md for the limit.
* The cipher key is read from the environment variable `FESS_CONFIG_APP_CIPHER_KEY`,
  and a key given as `-Dfess.config.app.cipher.key` in `FESS_JAVA_OPTS` now logs a
  WARN at every start. Move the same value to the variable (see
  [Cipher key](README.md#cipher-key)); a different value makes the stored
  passwords undecryptable.
* Theme assets are no longer cached for a day, so a theme update shows without a
  hard reload.

OpenSearch moves from 3.9.0 to 3.10.1 (the `search01` image in `compose.yaml`). `docker compose pull` and `docker compose up -d` open the existing data directory (`data/opensearch/usr/share/opensearch/data`) as it is: the indices and the search results are unchanged, and no reindex or re-crawl is needed. A data directory that 3.10.1 has opened cannot be opened by 3.9.0 again, so copy it first (with the stack stopped) if you may need to go back.

## Upgrading from Fess 15.8

With the `compose.yaml` of this repository, a single `docker compose up -d`
moves Fess 15.8 to the Fess version in `compose.yaml` (the 15.11 snapshot on
`main`, 15.10.0 on `15.10.x`) and OpenSearch 3.8 to 3.10.1, so you cross several
Fess minor versions at once. Both options below
were tested this way with the 15.10 development build.

Fess 15.9 and later no longer ship Groovy; it is the `fess-script-groovy`
plugin now. Scheduled jobs created by an older version keep the **Groovy**
execution method, so without that plugin every job, including Default Crawler,
fails with `groovy is not found` and only WARN lines are logged. Choose one of
the following; the order of the steps matters.

* Keep Groovy: the plugin has to be in place when the new Fess starts. After
  `git pull` and `bash ./bin/setup.sh`, and before the `docker compose up -d`
  that starts the new Fess, delete the old jar and list the plugin in
  `FESS_PLUGINS` (see [Plugins](README.md#plugins)) with the version that matches
  Fess: `fess-script-groovy:15.11.0-SNAPSHOT` on `main`,
  `fess-script-groovy:15.10.0` on `15.10.x`. A jar built for an older Fess, such as
  `fess-script-groovy-14.1.0.jar`, must not be carried over.

  ```
  find data/fess/usr/share/fess/app/WEB-INF/plugin -name 'fess-script-groovy-*.jar' -delete
  ```

  On Linux the directory is owned by UID `1001`, so use `sudo`. If the new Fess
  is already running without the plugin, add it to `FESS_PLUGINS` and run
  `docker compose up -d` again.
* Move the jobs to JavaScript, which is what a fresh install uses. This is
  done in the Admin UI of the running new Fess: run the `find` command above to
  remove the old jar, start it, and then set *Execution Method* to
  `JavaScript` for each job under Admin > Scheduler. Until a job is switched it
  fails with `groovy is not found`; the jobs that run every minute, such as Log
  Aggregator and Thumbnail Generator, log a WARN each minute, so do this right
  after the start. The scripts of the default jobs run unchanged, except
  *Thumbnail Purger*, whose `1000L` has to become `1000` (a Java `long` literal
  is not valid JavaScript).

At startup Fess logs a WARN, `Settings use the script engine groovy, which is
not registered ...`, that counts every kind of setting still using Groovy
(scheduled jobs, document boost rules, and the scripts of web, file and data
configs and path mappings) and names the first three of each. Jobs are not the
only settings you may have to rewrite for JavaScript; list them with
`docker compose logs fess01 | grep 'is not registered'`.

Also delete the `crawling.user.agent` line from `system.properties` as
described under [Update](README.md#update).
