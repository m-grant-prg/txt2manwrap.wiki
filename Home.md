# txt2man Wrapper Script
Please navigate the wiki via the Page List to the right.


## Project Description
This AutoTools project produces a wrapper for txt2man to perform some string
manipulation not possible in Makefile.am on parameters to be passed to txt2man.

### Example
For example, ignoring subsequent parameters, a Makefile might invoke txt2manwrap
with the makefile target which would become txt2manwrap -t mget.1 which
txt2manwrap would convert to txt2man -t mget stripping the final '.*'.

In the Makefile.am

	mget.1: Makefile
		...
		txt2manwrap $(@F) $$section "File Manual" $@.tmp $@
		...
	mget.1: $(srcdir)/mget.1.man.in

Would produce a man page titled mget, not mget.1.

Blog
----
Occasionally useful blogs about my projects and development and packaging environments can be found at:
[https://techmiscellany.tech.blog/](https://techmiscellany.tech.blog/)
