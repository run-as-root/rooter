# ROOTER - templates

## OpenSearch Magento > 2.4.6 required (Elastic v8 = OpenSearch v2)

```nix
    services.opensearch = {
        enable = true;
        settings = {
            "http.port" = lib.strings.toInt ( config.env.DEVENV_OPENSEARCH_PORT);
            "transport.port" = lib.strings.toInt ( config.env.DEVENV_OPENSEARCH_TCP_PORT );
        };
    };
```

## Database: MariaDB or MySQL

The database server is selected with `services.mysql.package` in `devenv.nix`, e.g. `pkgs.mariadb_114` or `pkgs.mysql84`.
The templates only set MariaDB-only options (`query_cache_*`) when a MariaDB package is used. The magento2, magento1 and
laravel templates also disable binary logging (`skip-log-bin`), which MySQL 8.x enables by default.

The magento2 template defaults to MariaDB 11.4, which Magento supports from 2.4.8 on (as MySQL 8.4).
`mariadb_106` and `mysql80`, needed for Magento 2.4.7 and older, have been removed from nixpkgs after reaching end of
life. Take them from an older nixpkgs as described in [Pick packages from stable](#pick-packages-from-stable), e.g.
`github:NixOS/nixpkgs/nixos-25.11` with `package = pkgs-stable.mariadb_106;`. See the
[Adobe Commerce system requirements](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/system-requirements)
for the database versions each Magento release supports.

Importing a database created on MySQL 8.0 or MariaDB into MySQL 8.4 can fail on foreign keys that reference non-unique
keys. In that case add `restrict_fk_on_non_standard_key = "OFF";` to `settings.mysqld` (MySQL 8.4 only).

### Switching the database engine or version

The data directory `.devenv/state/mysql` is only initialised on the first start. MySQL can't open a data directory
created by MariaDB (and vice versa), and a failed first start leaves a half-initialised one behind.
Typical errors are `Table 'mysql.plugin' doesn't exist` and `Data Dictionary initialization failed`.

1. Dump the database if you still need it: `rooter mysql:dump`
2. Stop the environment: `rooter stop`
3. Change `services.mysql.package` in `devenv.nix`. Environments created from older templates also need
   `query_cache_size` and `query_cache_limit` removed before switching to MySQL.
4. Remove the old data directory: `rm -rf .devenv/state/mysql`
5. Start the environment: `rooter start` (the database and user are created again)
6. Import the dump: `rooter mysql:import dump-<timestamp>.sql`

Dumps don't always move cleanly between the engines, e.g. MariaDB 11.x collations like `utf8mb4_uca1400_ai_ci` don't
exist in MySQL.

A MariaDB upgrade to a newer major version (e.g. 10.6 to 11.4) can keep the data directory: change the package, start
the environment and run `mariadb-upgrade -u root` once.

## Pick packages from stable

Sometimes you need a package in a version which is not present in the current packages list but in an older version of
it.  
To get it we need to add the package source to the inputs in `devenv.yaml`, import and use it in `devenv.nix`

Start by adding the following code snippet to `devenv.yaml` inputs section

```yaml
  nixpkgs-stable:
    url: github:NixOS/nixpkgs/nixos-23.05
```

modifiy your `devenv.nix` file to include the import statement and make use of the package as shown for mysql.

```nix
let
    pkgs-stable = import inputs.nixpkgs-stable { system = pkgs.stdenv.system; };
in {
    # …
    services.mysql = {
        package = pkgs-stable.mariadb_104;
    };
}
```

This approach can be applied for other packages and package sources as well.

## Switch all packages to stable

1. edit devenv.yaml by adding the following block to the end of the file:
    ```yaml
    nixpkgs-unstable:
      url: github:NixOS/nixpkgs/nixpkgs-unstable
    ```
2. change default nixpkgs entry to:
```yaml
nixpkgs:
  url: github:NixOS/nixpkgs/nixos-23.05
```

3. edit devenv.nix by adding the following line to `let` section
```nix
let
    pkgs-unstable = import inputs.nixpkgs-unstable { system = pkgs.stdenv.system; };
in {
    #…
}
```
replace `pkgs.mailpit` with `pkgs-unstable.mailpit` in the whole file
(mailpit is not yet available in the stable channel of 23.05).  

> [!NOTE]  
> You might need to cleanup the state of some of the packages e.g. redis : `.devenv/state/redis` 
> With switching to stable packages sources, some packages can be downgraded to an older version,
> which is not compatible with state stored in `.devenv/state/`.

## Composer required in a specific version

modifiy your `devenv.nix` file to include the fetch for the composer phar in the version required and
create a shell script that takes precedence over the composer package in the nix store.

```nix
let
    # …
    composerPhar = builtins.fetchurl{
        url = "https://github.com/composer/composer/releases/download/2.2.22/composer.phar";
        sha256 = "1lmibmdlk2rsrf4zr7xk4yi5rhlmmi8f2g8h2izb8x4sik600dbx";
    };
    # …
in {
    # …
    scripts.composer.exec = ''
        php ${composerPhar} $@
    '';
    # …
}
```

## Blackfire

Add Blackfire to the list of php extensions to install:
```nix
    languages.php = {
        enable = true;
        package = inputs.phps.packages.${builtins.currentSystem}.php81.buildEnv {
            extensions = { all, enabled }: with all; enabled ++ [ redis xdebug xsl blackfire ];
        };
    };    
```
Enable blackfire service:
```nix
    services.blackfire = {
        enable = true;
        client-id = "<insert-your-client-id>";
        client-token = "<insert-your-client-token>";
        server-id = "<insert-your-server-id>";
        server-token = "<insert-your-server-token>";
    };
```
Finally, stop the rooter environment, make sure the environment re-initialises, start the rooter environment again.