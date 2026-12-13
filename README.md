# Ferestre dnf repository

Fedora packages of [Ferestre](https://github.com/amr0th/ferestre), x86_64.

## Install

```sh
sudo dnf config-manager addrepo --from-repofile=https://raw.githubusercontent.com/amr0th/ferestre-rpm/main/ferestre.repo
sudo dnf install ferestre
```

After that, `sudo dnf upgrade` brings each new release.

dnf asks once to import the signing key:

```
Ferestre packages <5495537+amr0th@users.noreply.github.com>
283E 3BF4 0BB4 A345 54DA  7CBD 6F44 9853 1E72 261E
```

Since Ferestre 0.1.33 the packages are signed with this key, which replaces
`F770 AC42 CAF0 AB96 2B24  C42D D25D 6323 7A1A 84F2`. If you installed an
earlier release, `sudo dnf upgrade` asks once to import the new key: accept it.

## How it works

Only the metadata lives here: `fedora/x86_64/repodata`, with `repomd.xml`
signed beside it. The packages are the signed RPMs attached to the releases of
amr0th/ferestre, which the metadata points at. The repository always lists the
newest release.

`packaging/rpm/publish-repo.sh` in amr0th/ferestre signs a release's RPM and
writes the metadata here.
