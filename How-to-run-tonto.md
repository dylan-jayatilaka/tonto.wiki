> **This page has moved.** Its content now lives in the [Tonto repository](https://github.com/dylan-jayatilaka/tonto) under `docs/`, versioned with the code. This copy is no longer maintained — see the [wiki home](Home) for where everything went.

---

## Example input

Look in the directories in the `tests/`` folder for examples.

* Example input files are always called `stdin` 

* Example output files are always called `stdout`. 

* Some of these examples need auxiliary input data files, which are
  also there.

* The file called `IO` lists the auxiliary files needed as input. 
  It also lists temporary files produced while running the program
  that should be deleted.

## Running tonto

1. Make an input file called `stdin` ... or copy one you like from the
   `tests/` folder

2. run the `tonto` executable from the build directory.

Congratulations --- you just ran Tonto!

## Practical set-up

Of couse you can copy this executable wherever you like. 

* Generally you will also need to copy the `basis_sets` folder to the
  same place (or else tell where it is in the `stdin` input file). 

* I usually make a symbolic link (or alias) with the name `tonto`.
  Imaginative. This way, if you recompile after an update all your
  versions are up-to-date. 

* For long jobs, it is worthwhile to give a particular program a
  descriptive name like `tonto.this-is-for-oxalic-acid`. Then if you
  have multiple jobs runnung you can differentiate them.
