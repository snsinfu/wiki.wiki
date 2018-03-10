## Get the list of source files

```console
rpmspec -q --srpm --qf '[%{source}\n]' package.spec
```

## Download sources

```console
spectool -g --directory /path/to/outdir package.spec
```

## References

- https://www.unix.com/man-page/linux/8/rpmspec
- https://www.unix.com/man-page/all/1/spectool
- http://ftp.rpm.org/max-rpm/ch-queryformat-tags.html