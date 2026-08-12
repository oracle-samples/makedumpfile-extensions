makedumpfile-extensions
=======================

This repository contains extensions to [makedumpfile][1], enumerated below.

1. `userstack`: Attempts to include the memory pages for each userspace
    thread's stack. This can make it possible to unwind userspace process
    stacks using a vmcore, for example with [drgn][2]'s [contrib/pstack.py][3]
    script or [Corelens'][4] pstack module.
2. `elfheader`: Includes the first page of any ELF file in the page cache which
   is mapped to userspace. This inspired by bit 4 of `coredump_filter` (see
   [core(5)][5]) for userspace core dumps. By including the header of an ELF
   file, it's likely that a debugger can identify its build ID and use that to
   find debugging information for it. This helps when used in combination with
   the userstack extension.

Building
--------

1. Copy all source files to the `extensions/` directory of makedumpfile.
2. Adjust `extensions/Makefile` to add the following lines:
```makefile
CONTRIB_SO += userstack.so elfheader.so
userstack.so: vma_rbtree.c vma_rbtree.h vma_mtree.c vma_mtree.h
```
3. From the makedumpfile root, use `make extensions` to build.

Contributing
------------

Please see [CONTRIBUTING.md](./CONTRIBUTING.md)

[1]: https://github.com/makedumpfile/makedumpfile/
[2]: https://github.com/osandov/drgn
[3]: https://github.com/osandov/drgn/blob/main/contrib/pstack.py
[4]: https://github.com/oracle-samples/drgn-tools
[5]: https://man7.org/linux/man-pages/man5/core.5.html
