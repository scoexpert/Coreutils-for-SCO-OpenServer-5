# GNU coreutils for SCO OpenServer 5

The everyday Unix commands as you know them from Linux: `ls` with sizes you can read, `sort -h`, `du -h`, `sha256sum`, `timeout`, `date` that can add a week, and about 95 more.

Each one has a `g` in front of its name, so `ls` becomes `gls` and `sort` becomes `gsort`. SCO's own commands stay as they are, and nothing that depends on them changes.

This is GNU coreutils 9.13, packaged by SCO Expert and tested on OpenServer 5.0.5, 5.0.6 and 5.0.7. It needs nothing else installed.

**[Download GNU coreutils 9.13](https://github.com/scoexpert/Coreutils-for-SCO-OpenServer-5/releases/latest)** · [More SCO OpenServer 5 binaries](https://scoexpert.com/guides/sco-openserver-5-binaries/)

## Install

If you already have our 9.12 or 8.32, read [Update from 9.12 or 8.32](#update-from-912-or-832) first.

As root, in an empty directory on the SCO machine, download the package with [our curl](https://github.com/scoexpert/curl-for-SCO-OpenServer-5):

```sh
/usr/local/bin/curl -LO https://github.com/scoexpert/Coreutils-for-SCO-OpenServer-5/releases/download/v9.13/coreutils-9.13-vols.tar.gz
```

Or download it on another machine and copy it over. Then, in the same directory:

```sh
gunzip -c coreutils-9.13-vols.tar.gz | tar xf -
/etc/custom -i -z `pwd`/coreutils-9.13-vols -p Scoexpert:COREUTIL
/etc/custom -v strict -p Scoexpert:COREUTIL
/usr/local/bin/gls --version
```

The third command should report 0 discrepancies, and the last one should show 9.13. If it doesn't, the reason is in `/var/adm/coreutils-ccs.log`.

## Update from 9.12 or 8.32

If you installed either of those packages, install the new one the same way. `custom` asks you to confirm the upgrade. Answer `i`.

If you unpacked 8.32 by hand, it stays in `/usr/local/coreutils-8.32`. Take that directory out of your `PATH` when you no longer need it.

## Use it

```sh
gls -lh /u/data                       # sizes in K, M and G
gdu -sh /u/* | gsort -h               # what is using the space, biggest last
gdate -d 'next friday' +%Y-%m-%d
gsha256sum backup.tar
gtimeout 60 ./report.sh               # stop it if it takes more than a minute
```

To use some of them by their usual names, add aliases to your `.profile`. This works in `ksh` and `bash`, but not in `sh`:

```sh
alias ls='gls --color=auto'
alias ll='gls -lh --color=auto'
```

Colours need [a terminal set up for them](https://scoexpert.com/guides/putty-settings-sco-openserver/).

## What's new in 9.13

- `gsplit -n r/N` works, for any number of files, and `gdd` can seek by bytes, as in `seek=3B`. Neither worked in our 9.12
- `gtail -f` and `gtail -F` notice when a log is cut short or replaced
- `gcp -i` and `gmv -i` no longer treat your "no" as an error
- `gtac`, `gsplit` and `gsort` have fixes for lost data and for commands that could hang
- `gchgrp -v` and `gchown -v` name the right owner
- New options: `gtimeout -q` ends quietly, and `gtr -u` writes each character straight away

If a script uses `gcp -i` or `gmv -i` and checks for an error to see whether you said no, change that check.

And since 8.32:

- `gdu` and `gls -s` show the space files really take. 8.32 showed half
- `gls` and `gexpr` no longer fail with a false error on 5.0.6 when the language is set to `C`
- `gln -sfn` replaces a link to a directory, and `gnice` can raise a priority for root
- Error messages name the command, where 8.32 printed `?`
- Six years of fixes and new options from the GNU project

## Good to know

- **Copying other people's files:** on OpenServer, `gcp -p` or `gcp -a` by an ordinary user gives the copy to the file's owner. Use `gcp --preserve=mode,timestamps` instead.
- **`gshuf`, `gsort -R` and `gshred`** take their random numbers from the clock. That's fine for shuffling a list, but not for making passwords.
- **No longer included:** `gkill` and `guptime`, because SCO has its own, and `gchcon` and `gruncon`, which are for SELinux.
- **Limits:** files up to 2 GB and dates up to January 2038, as everywhere on OpenServer. Accented letters and other UTF-8 characters are treated as separate bytes.
- **Earlier versions** are still available: [9.12](https://github.com/scoexpert/Coreutils-for-SCO-OpenServer-5/releases/tag/v9.12) and [8.32](https://github.com/scoexpert/Coreutils-for-SCO-OpenServer-5/releases/tag/v1.1.0).

## Remove

```sh
/etc/custom -p Scoexpert:COREUTIL -r
```

## Source

`coreutils-9.13-source.tar.gz` on the [release page](https://github.com/scoexpert/Coreutils-for-SCO-OpenServer-5/releases/latest) has the original source with our seven small changes. The changes, and how it was built, are also in [sco](sco/README).

## Licence

GNU coreutils is free to use and share under the [GNU GPL version 3](LICENCE).
