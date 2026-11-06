## Introduction

In this example we will showcase a proof of concept of Nixposer. We will use it to manually replace the remote dependencies of the Composer tool with packages fetched into the Nix store. While we do this by hand here, the whole process will ultimately be wrapped up and automated in a companion Nix library toolkit.

## Steps

### Preparation

First, let's make sure we have every tool this example needs on hand: `git`, `jq`, `composer`, and Nixposer itself. Conveniently, a single Nix shell can provision all of them at once.

```sh
nix shell github:majkrzak/nixposer nixpkgs#git nixpkgs#jq nixpkgs#phpPackages.composer
```

We will also switch to a fresh directory to avoid unnecessary pollution.

```sh
mkdir -p /tmp/example
cd /tmp/example
```

### Clone the example project

We will be working on the official implementation of the Composer tool. To get it, let's clone the GitHub repository:

```sh
git clone git@github.com:composer/composer
```

In case you have no SSH keys set up with GitHub, clone over HTTPS instead:

```sh
git clone https://github.com/composer/composer
```

### Run Nixposer

This is the first Nixposer-specific step. The following snippet extracts every package as `name@version` from the lock file and hands each one to `nixposer memo`, which fetches it from Packagist and saves it in the local Nix binary cache as a content-addressed NAR. Afterwards, `nixposer index` scans the cache, assembles a Composer v2-compatible repository out of what's inside, and saves it back into the cache too. The proper Nix library tooling, including dependencies built via `builtins.copyClosure`, isn't there yet, so we have to manually copy the artifacts from the cache into the store.

```sh
jq -r '(.packages + (.["packages-dev"] // []))[] | "\(.name)@\(.version)"' composer/composer.lock | xargs -n 1 nixposer memo | xargs -n 1 nix copy --from file://$(pwd)
REPO=$(nixposer index)
nix copy --from file://$(pwd) $REPO
```

### Update dependencies

Now we are ready to swap the remote Packagist repository out for the Nixposer-generated local one. When we then run the update, Composer will rewrite the lock file's dist URLs to point into /nix/store, and populate the vendor directory straight from the Nix store.

```sh
cd composer
composer config repos.packagist false
composer config repo.nixposer composer file://$REPO
composer update --lock
```
