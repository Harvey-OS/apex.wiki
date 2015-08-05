#  What is this

This is Plan 9 ANSI/POSIX environment (APE) for amd64 built with gcc (and soon, I hope, clang).

This file is a quick list of instructions to get you started quickly.


Prerequisites
=============

To build APE and play with it, you need to have git, golang, qemu, gcc,
binutils and bison installed. And of course, a running Harvey OS to use it.
On a Debian, Ubuntu or other .deb system, you should be able to get going with

	sudo aptitude install git golang build-essential bison qemu-system


GERRIT
======

Before at all, you can clone the repo wherever you want, now APE for Harvey is tree independent. So you needn't use $HARVEY/sys/src/ape and its related bin/lib/include directories anymore.

We use gerrithub.io for code-review. If you want to submit changes, go to

	https://review.gerrithub.io/#/admin/projects/Harvey-OS/ape

and check out the repository from gerrithub rather than github. The clone
command will probably look something like this:

	git clone ssh://USERNAME@review.gerrithub.io:29418/Harvey-OS/ape

you'll need to run a few commands inside the top-level directory to get set
up for code-review:

	cd ape
	curl -Lo .git/hooks/commit-msg http://review.gerrithub.io/tools/hooks/commit-msg
	chmod u+x .git/hooks/commit-msg
	git config remote.origin.push HEAD:refs/for/master

You're now all set, you can build the whole thing just by running

	make

which should take maybe less than a minute.
It will build libap.a and libbsd.a only. That is all that you need to compile ANSI C programs for Harvey.

You can build libs separately typing make inside every directory lib or even inside ap lib, typing make in every directory of sources included (amd64, gen, math, plan9, posix and stdio).

Once building is complete, you can boot Harvey (see its wiki).

Rules and tricks to patch commits or fix code with gerrithub repo are the same as in Harvey repo. (One more time see Harvey's wiki).
More information on using Gerrit can be found on the gerrithub.io website.


Getting go9p to serve your files
================================

This instructions are for having a file server to Harvey from another machine, in order to test ANSI/POSIX programs compiled with APE runtime.

All of this must be done from root of the Harvey's tree repo.
The currently recommended way of doing this is to run go9p/ufs as the file
server for harvey. You can get go9p/ufs in the following way

	cd util
	mkdir go
	cd go
	export GOPATH=$(pwd)
	go get github.com/rminnich/go9p
	go get github.com/rminnich/go9p/ufs
	go get github.com/rminnich/go9p
	go install github.com/rminnich/go9p/ufs
	cp bin/ufs ..

After these, you have util/ufs, and you can use

	(export HARVEY=$(pwd) && cd sys/src/9/k10 && sh ../../../../util/GO9PRUN)

to boot with ufs serving the harvey directory for your harvey instance. Once
harvey is up, you can telnet onto it with

	util/telnet localhost:5555

Where 5555 is forwarded to the harvey instance. This gives you a prompt 
without any security. Once you have the prompt, you can mount the harvey
directory as your root like this (10.0.2.2 is what qemu has as the host)

	srv tcp!10.0.2.2!5640 ape
	mount -a /srv/ape /mnt

Now you can mount your APE dir to whatever, for example:

	bind -a /mnt/bin /bin
