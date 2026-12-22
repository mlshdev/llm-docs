> Pinned source for Grafana v13.4.1: [docs/sources/upgrade-guide/upgrade-v13/upgrade-v13.4/index.md](https://github.com/grafana/grafana/blob/fe71560c5b99cec28dd57b2ebd72aae7bdd6212b/docs/sources/upgrade-guide/upgrade-v13/upgrade-v13.4/index.md)

# Upgrade to Grafana v13.4

We recommend that you upgrade Grafana often to stay current with the latest fixes and enhancements.
Because Grafana upgrades are backward compatible, the upgrade process is straightforward, and dashboards and graphs will not change.

In addition to common tasks you should complete for all versions of Grafana, there might be additional upgrade tasks to complete for a version.

> **Note**
>
> There might be breaking changes in some releases. We outline all these changes in the [What's New](https://grafana.com/docs/grafana/v13.4/whatsnew/) document.

For versions of Grafana prior to v9.2, we published additional information in the [Release Notes](https://grafana.com/docs/grafana/v13.4/release-notes/).

When available, we list all changes with links to pull requests or issues in the [Changelog](https://github.com/grafana/grafana/blob/main/CHANGELOG.md).

> **Note**
>
> When possible, we recommend that you test the Grafana upgrade process in a test or development environment.

# Back up Grafana

This topic explains how to back up a local Grafana deployment, including configuration, plugin data, and the Grafana database.

## Back up the Grafana configuration file

Copy Grafana configuration files that you might have modified in your Grafana deployment to a backup directory.

The Grafana configuration files are located in the following directories:

- Default configuration: `$WORKING_DIR/defaults.ini` (Don't change this file)
- Custom configuration: `$WORKING_DIR/custom.ini`

For more information on where to find configuration files, refer to [Configuration file location](https://grafana.com/docs/grafana/v13.4/setup-grafana/configure-grafana/#configuration-file-location).

> **Note**
>
> If you installed Grafana using the `deb` or `rpm` packages, then your configuration file is located at
> `/etc/grafana/grafana.ini`. This path is specified in the Grafana `init.d` script using `--config` file parameter.

## Back up plugin data

Installing plugins in Grafana creates a folder for each plugin with its associated files and data. Copy all files and folders recursively from this location to your backup repository.

The Grafana plugin files are located in the following directories:

- Default location for plugins in a binary or source installation: `$WORKING_DIR/data/plugins`
- Default location for plugins in a `deb` or `rpm` package: `/var/lib/grafana/plugins`. This path is specified in the Grafana init.d script using `--config` file parameter.

## Back up the Grafana database

We recommend that you back up your Grafana database so that you can roll back to a previous version, if required.

### SQLite

The default Grafana database is SQLite, which stores its data in a single file on disk. To back up this file, copy it to your backup repository.

> **Note**
>
> To ensure data integrity, shut down your Grafana service before backing up the SQLite database.

The SQLite database file is located in one of the following directories:

- Default location for SQLite data in a binary or source installation: `$WORKING_DIR/data/grafana.db`
- Default location for SQLite data in a `deb` or `rpm` package: `/var/lib/grafana/grafana.db`. This path is specified in the Grafana
  init.d script using `--config` file parameter.

### MySQL

To back up or restore a MySQL Grafana database, run the following commands:

```bash
backup:
> mysqldump -u root -p[root_password] [grafana] > grafana_backup.sql

restore:
> mysql -u root -p grafana < grafana_backup.sql
```

### Postgres

To back up or restore a Postgres Grafana database, run the following commands:

```bash
backup:
> pg_dump grafana > grafana_backup

restore:
> psql grafana < grafana_backup
```

## Upgrade Grafana

The following sections provide instructions for how to upgrade Grafana based on your installation method. For more information on where to find configuration files, refer to [Configuration file location](https://grafana.com/docs/grafana/v13.4/setup-grafana/configure-grafana/#configuration-file-location).

### Debian

To upgrade Grafana installed from a Debian package (`.deb`), complete the following steps:

1. In your current installation of Grafana, save your custom configuration changes to a file named `<grafana_install_dir>/grafana.ini`.

   This enables you to upgrade Grafana without the risk of losing your configuration changes.

2. [Download](https://grafana.com/grafana/download?platform=linux) the latest version of Grafana.

3. Run the following `dpkg -i` command.

   ```bash
   wget <debian package url>
   sudo apt-get install -y adduser
   sudo dpkg -i grafana_<version>_amd64.deb
   ```

### APT repository

To upgrade Grafana installed from the Grafana Labs APT repository, complete the following steps:

1. In your current installation of Grafana, save your custom configuration changes to a file named `<grafana_install_dir>/grafana.ini`.

   This enables you to upgrade Grafana without the risk of losing your configuration changes.

2. Run the following commands:

   ```bash
   sudo apt-get update
   sudo apt-get upgrade
   ```

Grafana automatically updates when you run `apt-get upgrade`.

### Binary .tar file

To upgrade Grafana installed from the binary `.tar.gz` package, complete the following steps:

1. In your current installation of Grafana, save your custom configuration changes to the custom configuration file, `custom.ini` or `grafana.ini`.

   This enables you to upgrade Grafana without the risk of losing your configuration changes.

2. [Download](https://grafana.com/grafana/download) the binary `.tar.gz` package.

3. Extract the downloaded package and overwrite the existing files.

### RPM or YUM

To upgrade Grafana installed using RPM or YUM complete the following steps:

1. In your current installation of Grafana, save your custom configuration changes to a file named `<grafana_install_dir>/grafana.ini`.

   This enables you to upgrade Grafana without the risk of losing your configuration changes.

2. Perform one of the following steps based on your installation.
   - If you [downloaded an RPM package](https://grafana.com/grafana/download) to install Grafana, then complete the steps documented in [Install Grafana on Red Hat, RHEL, or Fedora](https://grafana.com/docs/grafana/v13.4/setup-grafana/installation/redhat-rhel-fedora/) or [Install Grafana on SUSE or openSUSE](https://grafana.com/docs/grafana/v13.4//setup-grafana/installation/suse-opensuse/) to upgrade Grafana.

   - If you used the Grafana YUM repository, run the following command:

     ```bash
     sudo yum update grafana
     ```

   - If you installed Grafana on openSUSE or SUSE, run the following command:

     ```bash
     sudo zypper update
     ```

### Docker

To upgrade Grafana running in a Docker container, complete the following steps:

1. Use Grafana [environment variables](https://grafana.com/docs/grafana/v13.4/setup-grafana/configure-grafana/#override-configuration-with-environment-variables) to save your custom configurations; this is the recommended method. Alternatively, you can view your configuration files manually by accessing the deployed container.

   This enables you to upgrade Grafana without the risk of losing your configuration changes.

2. Run a commands similar to the following commands.

   > **Note**
   >
   > This is an example. The parameters you enter depend on how you configured your Grafana container.

   ```bash
   docker pull grafana/grafana
   docker stop my-grafana-container
   docker rm my-grafana-container
   docker run -d --name=my-grafana-container --restart=always -v /var/lib/grafana:/var/lib/grafana grafana/grafana
   ```

### Windows

To upgrade Grafana installed on Windows, complete the following steps:

1. In your current installation of Grafana, save your custom configuration changes to a file named `<grafana_install_dir>/conf/custom.ini`.

   This enables you to upgrade Grafana without the risk of losing your configuration changes.

2. [Download](https://grafana.com/grafana/download) the Windows binary package.

3. Extract the contents of the package to the location in which you installed Grafana.

   You can overwrite existing files and folders, when prompted.

### Mac

To upgrade Grafana installed on Mac, complete the following steps:

1. In your current installation of Grafana, save your custom configuration changes to the custom configuration file, `custom.ini`.

   This enables you to upgrade Grafana without the risk of losing your configuration changes.

2. [Download](https://grafana.com/grafana/download) the Mac binary package.

3. Extract the contents of the package to the location in which you installed Grafana.

   You can overwrite existing files and folders, when prompted.

## Update Grafana plugins

After you upgrade Grafana, we recommend that you update all plugins because a new version of Grafana
can make older plugins stop working properly.

Run the following command to update plugins:

```bash
grafana cli plugins update-all
```

## Technical notes

### Annotation table migration

**Plan for a longer startup and increased disk usage when upgrading to Grafana v13.4**

Upgrading to Grafana v13.4 adds an `alert_uid` column and an index on `(org_id, alert_uid)` to the `annotation` table. Grafana builds the index during the database migrations it runs at startup, so on a large `annotation` table, Grafana takes longer to start. After startup, alerting fills in `alert_uid` on existing alert annotations in the background, which updates those rows.

On PostgreSQL, building the index also blocks inserts, updates, and deletes on the `annotation` table until the build finishes. During that time, other Grafana instances that share the database can't save annotations, including alert state changes recorded as annotations.

Environments with large annotation datasets can experience:

- Extended Grafana startup time while the index builds
- Blocked annotation writes during the index build on PostgreSQL
- Increased disk usage on the database data volume from the new index and the updated alert annotation rows
- Extended downtime during the upgrade process

#### How do I know if I'm affected?

You're affected if you have a large `annotation` table in your database.

To check your annotation table size, connect to your database and check the table size.

For PostgreSQL, run the following query:

```sql
SELECT
    pg_size_pretty(pg_relation_size('annotation'))       AS table_size,
    pg_size_pretty(pg_indexes_size('annotation'))        AS indexes_size,
    pg_size_pretty(pg_total_relation_size('annotation')) AS total_size;
```

For MySQL, run the following query:

```sql
SELECT
    ROUND(data_length / 1024 / 1024, 2) AS table_size_mb,
    ROUND(index_length / 1024 / 1024, 2) AS indexes_size_mb,
    ROUND((data_length + index_length) / 1024 / 1024, 2) AS total_size_mb
FROM information_schema.tables
WHERE table_schema = DATABASE()
    AND table_name = 'annotation';
```

For SQLite, check the database file size directly, as SQLite stores all tables in a single file. You can run the following command from your terminal:

```bash
ls -lh <PATH/TO/GRAFANA.DB>
```

If your total size is several gigabytes or more, you should plan accordingly before upgrading.

#### What should I do before upgrading?

Before you upgrade, take the following steps:

1. **Verify available disk space**: Ensure you have free disk space on your database data volume for the new index and for the updated alert annotation rows.

2. **Review your annotation data**: Consider whether you need to retain all historical annotations.

3. **Clean up old annotations (optional)**: If you have annotations you don't need, remove them before upgrading. A smaller table makes the index build faster.

4. **Create the column and index yourself on PostgreSQL (optional)**: To avoid blocking annotation writes during the upgrade, create the column and index before upgrading. For more information, refer to [Create the column and index before upgrading on PostgreSQL](#create-the-column-and-index-before-upgrading-on-postgresql).

5. **Back up your database**: Always back up your Grafana database before performing an upgrade. For more information, refer to [Back up Grafana](#back-up-grafana).

#### Create the column and index before upgrading on PostgreSQL

On PostgreSQL, you can create the `alert_uid` column and its index yourself while your current version of Grafana keeps running. Use `CREATE INDEX CONCURRENTLY` to build the index without blocking writes. When Grafana v13.4 starts, it finds that the column and index already exist and skips both migrations.

Grafana checks for the column and the index by name only. Use the exact names, types, and quoting in the following steps. Otherwise, Grafana creates a second index or the migration fails.

Before you begin, ensure you have the following:

- A PostgreSQL user that owns the `annotation` table, such as the user Grafana connects with.
- A client that runs each statement on its own, outside a transaction, such as `psql`. PostgreSQL doesn't allow `CREATE INDEX CONCURRENTLY` inside a transaction block.

To create the column and index, complete the following steps:

1. **Add the column**

   Adding a column takes a brief exclusive lock on the table. If a long-running query holds a lock on `annotation`, the `ALTER TABLE` waits, and other queries queue behind it. Set a lock timeout so the statement fails quickly instead, and retry it if it times out:

   ```sql
   SET lock_timeout = '5s';
   ALTER TABLE "annotation" ADD COLUMN "alert_uid" VARCHAR(253) NOT NULL DEFAULT '';
   ```

   The column has a constant default, so PostgreSQL adds it without rewriting the table. Your current version of Grafana ignores the new column.

2. **Build the index concurrently**

   `CREATE INDEX CONCURRENTLY` takes longer than a regular index build, and it waits for transactions that are already running on the database to finish before it completes.

   Run the following statement. Keep the double quotes around the index name, because the name is case-sensitive:

   ```sql
   CREATE INDEX CONCURRENTLY "IDX_annotation_org_id_alert_uid" ON "annotation" ("org_id", "alert_uid");
   ```

3. **Verify the index is valid**

   If a concurrent index build fails or is canceled, PostgreSQL leaves an invalid index behind. Grafana checks only whether the index exists, not whether it's valid, so it would skip the migration and keep the invalid index.

   Run the following query and confirm that `indisvalid` is `t`:

   ```sql
   SELECT indexrelid::regclass AS index_name, indisvalid
   FROM pg_index
   WHERE indexrelid = '"IDX_annotation_org_id_alert_uid"'::regclass;
   ```

   If `indisvalid` is `f`, drop the index and repeat the previous step:

   ```sql
   DROP INDEX CONCURRENTLY "IDX_annotation_org_id_alert_uid";
   ```

4. **Upgrade Grafana**

   Upgrade to Grafana v13.4. During startup, the Grafana server log shows the following message for both the `Add alert_uid column to annotation table` and the `Add index for org_id_alert_uid on annotation table` migrations:

   ```text
   Skipping migration: Already executed, but not recorded in migration log
   ```

#### What should I do after upgrading?

After upgrading to Grafana v13.4, alerting fills in `alert_uid` on existing alert annotations in the background, in batches. This doesn't block Grafana. If Grafana restarts before it finishes, it continues on the next startup.

To check how many alert annotations are still waiting, run the following query:

```sql
SELECT count(*) FROM annotation WHERE alert_id > 0 AND alert_uid = '';
```

When the query returns `0`, you can reclaim disk space from the updated rows by performing database maintenance operations during a maintenance window.

For PostgreSQL, run a `VACUUM FULL` operation on the `annotation` table:

```sql
VACUUM FULL annotation;
```

For MySQL, run an `OPTIMIZE TABLE` operation on the `annotation` table:

```sql
OPTIMIZE TABLE annotation;
```

For SQLite, run a `VACUUM` operation on the database:

```sql
VACUUM;
```

These operations require a lock on the table and may take significant time depending on the table size. Plan to run these during a low-traffic period.
