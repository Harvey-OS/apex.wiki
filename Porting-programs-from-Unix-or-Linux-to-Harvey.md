### Building in Linux

One of the main Harvey's features is that you can compile in Linux (or Mac, or BSD) and run into Harvey, thanks to Harvey's standard ABIs and ELF64 support.

We're working on native toolchain, for now GCC, so you can get more information about in our [list](http://groups.google.com/forum/#!forum/harvey). Clang will come in relative near future.

What do you need to port a program from Linux/Unix into Harvey for now? well, first a working Linux. The process is simple: you will have to run _configure_ with some parameters to ensure it's compatible and most of C code needed is implemented in APEX library. This doesn't mean that it will be built without any problem in case _configure_ runs nicely, there could be exclusive parts not implemented in Harvey by design, for example symlinks (this implementation is scheduled) or functions missing in APEX library. APEX should has now all what you need to port software from BSD and Linux world, but out there, programmers frecuently use concrete libraries or other kind of dependencies that Harvey couldn't have yet.

So before porting any program or application, **first** look for carefully the documentation and information available about it to know all what you will need. Because you'll have to port any third party library that this program or application could use. APEX is just C, not SDL, X11, libboost for C++, etc...

For now we have a working Linux system and tons of docs about the program we want to port. The program was written in C, because for now only Go or C are supported in Harvey until native toolchain could be released. So let's go with configure part.

More usual issue is that you'll find and _autoconf_ setup in the program you want to port. So you need to ensure that _configure_ detects all things what programs needs, in APEX or in other libraries needed and previously ported. Since we are not in a Harvey system, you will need to pass some standard options to every _configure_ script by default:

        ./configure CFLAGS="-I$PATHTO/harvey/apex/amd64/include -I$PATHTO/harvey/apex/include -I$PATHTO/source/harvey/sys/include -mno-red-zone -ffreestanding -fno-builtin -nostdlib -trigraphs -D_SUSV2_SOURCE -D_POSIX_SOURCE -D_LIMITS_EXTENSION -D_BSD_SOURCE -D_BSD_EXTENSION -DHAVE_SOCK_OPTS -DHARVEY" LDFLAGS="-static $PATHTO/harvey/apex/amd64/lib/crt1.o $PATHTO/harvey/apex/amd64/lib/crti.o $PATHTO/harvey/apex/amd64/lib/crtn.o -L$PATHTO/harvey/apex/amd64/lib -L$PATHTO/harvey/amd64/lib" LIBS="-lbsd -lap -lc" LIBM="" --prefix=$PATHTO/harvey/apex/ports --host=x86_64-linux-gnu --build=x86_64-harvey-elf --target=x86_64-harvey-elf --disable-shared --$FOO_CONFIGURE_PARAMS_NEEDED[num]

Where _$PATHTO_ is your path where you have Harvey's repo **with the system built**, and _$FOO_CONFIGURE_PARAMS_NEEDED_ refers all of that kind of options in a configure setup: --without-foo --with-bar, etc... what could be requiered by the program you're porting.

Be carefull and ensure you have properly set _--host, --build_ and _--target_ options, because if not, it won't work. This is a special case of cross compiling, because our cross compiler is the usual Linux compiler.

_LIBS_ must be setup, even you should do

        export LIBS="-lbsd -lap -lc"

 to ensure all subdirs in your program with their own _configure_ script can set the libs you need. This is  usually problematic, because GCC always set _-lgcc -lc_ automaticly, so many GNU scripts like _libtool_, won't add _-lc_. You'll know it when you see all of that "undefined foo" at linking time. The trick usually is add "-lc" to the appropiate place. Ask in our [list](http://groups.google.com/forum/#!forum/harvey) if you find any of this problems. (Don't forget to put "APEX:" at the begining of the topic in your mail).

If all _configure_ setup was well, you only need to type _make_, and cross your fingers until all went well. In case not, frecuently, you will need to look for in APEX if the undeclared function is present, but it's depending on a header not present in earthling (we are the aliens!) source, or didn't be right detected by _configure_. A common task would be _grep_ to _config.h_ to see what it has set up, and... over all, be patient is always a good method. Porting software is usually desperating.

After you succesfully built your program, just test booting Harvey and copying it into the disk of Harvey or in your Go9P/ninep server tree you were using. It's probable that first time you run it, it "suicides". Take **PC=num**, then

        objdump -S your_program_binary

and lookup for "num" in it. You'll have the place where it's dying. Now, I'll guess you're an experimented programmer and debugger.

Of course, porting from a Harvey system is very different, and it has also its own issues. Let's go to see them.

### Building in Harvey

TODO (pending on native toolchain... soon).