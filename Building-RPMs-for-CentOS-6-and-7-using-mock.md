## Spec file

### Correctly install the license file

CentOS 7 supports `license` macro while CentOS 6 does not. As a workaround, check for the existence of the  `_licensedir` macro and, if it does not exists, define `license` as an alias of `doc`.

```spec
%files
%{!?_licensedir:%global license %doc}
%license COPYING
```

See: https://pagure.io/packaging-committee/issue/411

## Build SRPMs for the target platforms

As an unprivileged mock user, run:

```console
/usr/bin/mock --root centos-6-x86_64 --buildsrpm --spec package.spec --sources path/to/sourcedir --resultdir path/to/outdir
/usr/bin/mock --root centos-7-x86_64 --buildsrpm --spec package.spec --sources path/to/sourcedir --resultdir path/to/outdir
```

The file name of a resulting SRPM would look like `package-1.2.3-1.el6.src.rpm` or something. The disttag el6 is defined in /mock/etc/centos-6-x86_64.cfg as the `dist` macro. The disttag is el7 for centos-7.

## Build RPMs for the target platforms

```console
/usr/bin/mock --root centos-6-x86_64 --rebuild --resultdir path/to/outdir package-1.2.3-1.el6.src.rpm
/usr/bin/mock --root centos-7-x86_64 --rebuild --resultdir path/to/outdir package-1.2.3-1.el7.src.rpm
```