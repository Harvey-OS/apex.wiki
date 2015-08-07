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

Rules and tricks to patch commits or fix code with gerrithub repo are the same as in Harvey's repo. (One more time see Harvey's wiki).
More information on using Gerrit can be found on the gerrithub.io website.


Running your programs
================================

You can use the Go9p server to serving your APE programs (see Harvey's wiki). In fact, you can put your APE binaries wherever you want, into Harvey's tree or not. That includes other file servers, imported directories, binded or mounted directories, etc... Just ensure that you have in your Harvey's path the destination directory to your Harvey's APE programs. Putting inside of one of the standard directories for binaries or using bind or mount.

Example:

	ajc@ajc-machine:~/source/c$ gcc -c -I /home/ajc/source/ape/amd64/include -I /home/ajc/source/ape/include -I . -mcmodel=small -O0 -fplan9-extensions -mno-red-zone -ffreestanding -fno-builtin -nostdlib -trigraphs -Wall -Wno-missing-braces -Wno-parentheses -Wno-unknown-pragmas -Wuninitialized -Wmaybe-uninitialized -g hello-posix.c

	ajc@ajc-Vostro-3560:~/source/c$ ld -o hello-posix -static hello-posix.o -L /home/ajc/source/ape/amd64/lib -L /home/ajc/source/harvey/amd64/lib -e_main -lap -lc

	ajc@ajc-Vostro-3560:~/source/c$ cat hello-posix.c 

	#include <stdio.h>

	int
	main (void)
	{
		printf("Hello world from ANSI!\n");
		return 0;
	}

	harvey@cpu% /ape/amd64/bin/hello-posix
	Hello world from ANSI!

As you can see, I have APE repo in my home, under source/ape. Note that we used -L pointing to where I have Harvey's runtime libs in order to link against libc.a (-lc). That's all you need from Harvey to compile ANSI programs to Harvey.
After that I setup Go9p and mounted my ape repo in /ape, to test my hello world.