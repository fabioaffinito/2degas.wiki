# Welcome to the 2degas wiki!

### What is inside:

**n26**

test system with 26 unpolarized electrons

**main.f** 

driver routine

**reptation.f** 

actual quantum monte carlo code

**fake_mpi**

if you want to run a serial code and nullify MPI calls you should compile with the files contained therein

**setup.f**

needed to prepare starting files

***
### How to compile 

* Serial version

`ifort main.f reptation.f fake_mpi/mpif.f -I ./fake_mpi/ -o rept.x`

* MPI version

`mpiifort main.f reptation.f -o rept.x`

* Setup

`ifort setup.f reptation.f  -o setup.x`
