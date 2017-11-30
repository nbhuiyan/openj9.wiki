Please refer to Matthew's instructions. I followed that as closely as possible, with a few modifications where needed.

1. `git clone https://github.com/ibmruntimes/openj9-openjdk-jdk9.git`
2. [Copy this Dockerfile using vim, nano, etc...](https://github.com/eclipse/openj9/blob/master/buildenv/docker/jdk8/x86_64/ubuntu16/Dockerfile)
3. Build the Docker image: `docker build -t openj9build -f Dockerfile .`
4. Run the docker image with the cloned repo in step 1 mounted: `docker run --rm -it  -v$PWD:/sandbox -v$HOME/open/jdk-9+181.openj9:/sdk openj9build  /bin/bash`
5. `root@9280bacfa0b7:~# apt-get update`
6. `root@9280bacfa0b7:~# apt-get install clang-3.8 llvm-3.8 libclang-3.8-dev llvm-3.8-dev`
7. `root@9280bacfa0b7:~# cd /sandbox/openj9-openjdk-jdk9/`
8. `root@9280bacfa0b7:/sandbox/openj9-openjdk-jdk9/# bash ./get_source.sh`
9. `root@9280bacfa0b7:/sandbox/openj9-openjdk-jdk9/# bash ./configure --with-freemarker-jar=/root/freemarker.jar`
    * This does not succeed as configure cannot find Boot JDK, which I fixed by running `apt-get install openjdk-8-jdk`
10. `root@9280bacfa0b7:/sandbox/openj9-openjdk-jdk9/# make images`
11. The next step is to find where the linter.mk file is located. According to Matthew's demo, it should have been in `/build/linux-x86_64-normal-server-release/vm/tr.source/trj9`, but the structure seems to have changed, and it is now in `/build/linux-x86_64-normal-server-release/vm/compiler/trj9`
12. Apply the patches shown in Matthew's document (in omr/tools/compiler/OMRChecker/test.py and create plugin.mk in the trj9 directory mentioned in the last step).
    * Note: Even if I go into the tools directory and build the plugin using clang-3.8, linter.mk builds it again anyway, and uses that .so file instead
13. cd to `/build/linux-x86_64-normal-server-release/vm/compiler/trj9`
14. Set environment variables: `J9SRC=/sandbox/build/linux-x86_64-normal-server-release/vm/`  `OMRCHECKER_DIR=/sandbox/omr/tools/compiler/OMRChecker/` `LLVM_CONFIG=llvm-config-3.8` `CLANG=clang++-3.8` `CXX_PATH=clang++-3.8`
15. Now, run the linter: `root@9280bacfa0b7:/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm/compiler/trj9# make -f linter.mk`

### Running make -f linter.mk

There are different issues I faced, and this is just the one that happens when I follow the steps above:
```
root@9280bacfa0b7:/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm/compiler/trj9# make -f linter.mk
../../compiler/trj9/build/scripts/guess-platform.sh: 38: ../../compiler/trj9/build/scripts/guess-platform.sh: [[: not found
../../compiler/trj9/build/platform/common.mk:32: PLATFORM not set. Guessing 'amd64-linux64-gcc'
clang++ -std=c++0x -w -fsyntax-only -ferror-limit=0  -Xclang -load -Xclang /sandbox/openj9-openjdk-jdk9/omr/tools/compiler/OMRChecker//OMRChecker.so -Xclang -add-plugin -Xclang omr-checker   -DBITVECTOR_BIT_NUMBERING_MSB -DUT_DIRECT_TRACE_REGISTRATION -DJ9_PROJECT_SPECIFIC -DJAVA_SPEC_VERSION=9 -DTR_HOST_X86 -DTR_HOST_64BIT -DBITVECTOR_64BIT -DLINUX -DTR_TARGET_X86 -DTR_TARGET_64BIT -DSUPPORTS_THREAD_LOCAL -D_LONG_LONG -DJ9HAMMER -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//omr/include_core' -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//omr/thread' -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//omr/gc/include' -I'../../compiler/trj9/x/amd64' -I'../../compiler/trj9/x' -I'../../compiler/trj9' -I'../../compiler' -I'../../omr/compiler/x/amd64' -I'../../omr/compiler/x' -I'../../omr/compiler' -I'../../omr' -I'../..' -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//codert_vm' -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//gc_include' -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//include' -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//gc_glue_java' -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//jit_vm' -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//nls' -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//oti' -I'/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//util' -o ../../compiler/trj9/env/annotations/AnnotationBase.cpp.linted -c ../../compiler/trj9/env/annotations/AnnotationBase.cpp
*** Error in `/usr/lib/llvm-3.8/bin/clang': free(): invalid next size (fast): 0x0000000002d132f0 ***
======= Backtrace: =========
/lib/x86_64-linux-gnu/libc.so.6(+0x777e5)[0x7f70eddc17e5]
/lib/x86_64-linux-gnu/libc.so.6(+0x8037a)[0x7f70eddca37a]
/lib/x86_64-linux-gnu/libc.so.6(cfree+0x4c)[0x7f70eddce53c]
/usr/lib/llvm-3.8/bin/clang(_ZN5clang14FrontendAction24CreateWrappedASTConsumerERNS_16CompilerInstanceEN4llvm9StringRefE+0x197)[0x99af67]
/usr/lib/llvm-3.8/bin/clang(_ZN5clang14FrontendAction15BeginSourceFileERNS_16CompilerInstanceERKNS_17FrontendInputFileE+0x1216)[0x99c336]
/usr/lib/llvm-3.8/bin/clang(_ZN5clang16CompilerInstance13ExecuteActionERNS_14FrontendActionE+0x106)[0x9703f6]
/usr/lib/llvm-3.8/bin/clang(_ZN5clang25ExecuteCompilerInvocationEPNS_16CompilerInstanceE+0x7c3)[0xa152b3]
/usr/lib/llvm-3.8/bin/clang(_Z8cc1_mainN4llvm8ArrayRefIPKcEES2_Pv+0x8d8)[0x6b3528]
/usr/lib/llvm-3.8/bin/clang(main+0x186c)[0x6affbc]
/lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0xf0)[0x7f70edd6a830]
/usr/lib/llvm-3.8/bin/clang(_start+0x29)[0x6b1969]
======= Memory map: ========
00400000-0192d000 r-xp 00000000 103:02 9707585                           /usr/lib/llvm-3.8/bin/clang
01b2c000-01bdd000 r--p 0152c000 103:02 9707585                           /usr/lib/llvm-3.8/bin/clang
01bdd000-01be0000 rw-p 015dd000 103:02 9707585                           /usr/lib/llvm-3.8/bin/clang
01be0000-01be2000 rw-p 00000000 00:00 0
02cc3000-02d2a000 rw-p 00000000 00:00 0                                  [heap]
7f70e8000000-7f70e8021000 rw-p 00000000 00:00 0
7f70e8021000-7f70ec000000 ---p 00000000 00:00 0
7f70ec8f7000-7f70ec985000 r-xp 00000000 103:02 10753929                  /sandbox/openj9-openjdk-jdk9/omr/tools/compiler/OMRChecker/OMRChecker.so
7f70ec985000-7f70ecb85000 ---p 0008e000 103:02 10753929                  /sandbox/openj9-openjdk-jdk9/omr/tools/compiler/OMRChecker/OMRChecker.so
7f70ecb85000-7f70ecb86000 r--p 0008e000 103:02 10753929                  /sandbox/openj9-openjdk-jdk9/omr/tools/compiler/OMRChecker/OMRChecker.so
7f70ecb86000-7f70ecb88000 rw-p 0008f000 103:02 10753929                  /sandbox/openj9-openjdk-jdk9/omr/tools/compiler/OMRChecker/OMRChecker.so
7f70ecb88000-7f70ecb9b000 r-xp 00000000 103:02 52040274                  /lib/x86_64-linux-gnu/libbsd.so.0.8.2
7f70ecb9b000-7f70ecd9a000 ---p 00013000 103:02 52040274                  /lib/x86_64-linux-gnu/libbsd.so.0.8.2
7f70ecd9a000-7f70ecd9b000 r--p 00012000 103:02 52040274                  /lib/x86_64-linux-gnu/libbsd.so.0.8.2
7f70ecd9b000-7f70ecd9c000 rw-p 00013000 103:02 52040274                  /lib/x86_64-linux-gnu/libbsd.so.0.8.2
7f70ecd9c000-7f70ecd9d000 rw-p 00000000 00:00 0
7f70ecd9d000-7f70ecea5000 r-xp 00000000 103:02 48503962                  /lib/x86_64-linux-gnu/libm-2.23.so
7f70ecea5000-7f70ed0a4000 ---p 00108000 103:02 48503962                  /lib/x86_64-linux-gnu/libm-2.23.so
7f70ed0a4000-7f70ed0a5000 r--p 00107000 103:02 48503962                  /lib/x86_64-linux-gnu/libm-2.23.so
7f70ed0a5000-7f70ed0a6000 rw-p 00108000 103:02 48503962                  /lib/x86_64-linux-gnu/libm-2.23.so
7f70ed0a6000-7f70ed0bf000 r-xp 00000000 103:02 48505281                  /lib/x86_64-linux-gnu/libz.so.1.2.8
7f70ed0bf000-7f70ed2be000 ---p 00019000 103:02 48505281                  /lib/x86_64-linux-gnu/libz.so.1.2.8
7f70ed2be000-7f70ed2bf000 r--p 00018000 103:02 48505281                  /lib/x86_64-linux-gnu/libz.so.1.2.8
7f70ed2bf000-7f70ed2c0000 rw-p 00019000 103:02 48505281                  /lib/x86_64-linux-gnu/libz.so.1.2.8
7f70ed2c0000-7f70ed2d8000 r-xp 00000000 103:02 48505072                  /lib/x86_64-linux-gnu/libpthread-2.23.so
7f70ed2d8000-7f70ed4d7000 ---p 00018000 103:02 48505072                  /lib/x86_64-linux-gnu/libpthread-2.23.so
7f70ed4d7000-7f70ed4d8000 r--p 00017000 103:02 48505072                  /lib/x86_64-linux-gnu/libpthread-2.23.so
7f70ed4d8000-7f70ed4d9000 rw-p 00018000 103:02 48505072                  /lib/x86_64-linux-gnu/libpthread-2.23.so
7f70ed4d9000-7f70ed4dd000 rw-p 00000000 00:00 0
7f70ed4dd000-7f70ed502000 r-xp 00000000 103:02 48505218                  /lib/x86_64-linux-gnu/libtinfo.so.5.9
7f70ed502000-7f70ed701000 ---p 00025000 103:02 48505218                  /lib/x86_64-linux-gnu/libtinfo.so.5.9
7f70ed701000-7f70ed705000 r--p 00024000 103:02 48505218                  /lib/x86_64-linux-gnu/libtinfo.so.5.9
7f70ed705000-7f70ed706000 rw-p 00028000 103:02 48505218                  /lib/x86_64-linux-gnu/libtinfo.so.5.9
7f70ed706000-7f70ed709000 r-xp 00000000 103:02 48503939                  /lib/x86_64-linux-gnu/libdl-2.23.so
7f70ed709000-7f70ed908000 ---p 00003000 103:02 48503939                  /lib/x86_64-linux-gnu/libdl-2.23.so
7f70ed908000-7f70ed909000 r--p 00002000 103:02 48503939                  /lib/x86_64-linux-gnu/libdl-2.23.so
7f70ed909000-7f70ed90a000 rw-p 00003000 103:02 48503939                  /lib/x86_64-linux-gnu/libdl-2.23.so
7f70ed90a000-7f70ed93b000 r-xp 00000000 103:02 52170845                  /usr/lib/x86_64-linux-gnu/libedit.so.2.0.53
7f70ed93b000-7f70edb3b000 ---p 00031000 103:02 52170845                  /usr/lib/x86_64-linux-gnu/libedit.so.2.0.53
7f70edb3b000-7f70edb3d000 r--p 00031000 103:02 52170845                  /usr/lib/x86_64-linux-gnu/libedit.so.2.0.53
7f70edb3d000-7f70edb3e000 rw-p 00033000 103:02 52170845                  /usr/lib/x86_64-linux-gnu/libedit.so.2.0.53
7f70edb3e000-7f70edb42000 rw-p 00000000 00:00 0
7f70edb42000-7f70edb49000 r-xp 00000000 103:02 52170853                  /usr/lib/x86_64-linux-gnu/libffi.so.6.0.4
7f70edb49000-7f70edd48000 ---p 00007000 103:02 52170853                  /usr/lib/x86_64-linux-gnu/libffi.so.6.0.4
7f70edd48000-7f70edd49000 r--p 00006000 103:02 52170853                  /usr/lib/x86_64-linux-gnu/libffi.so.6.0.4
7f70edd49000-7f70edd4a000 rw-p 00007000 103:02 52170853                  /usr/lib/x86_64-linux-gnu/libffi.so.6.0.4
7f70edd4a000-7f70edf0a000 r-xp 00000000 103:02 48503925                  /lib/x86_64-linux-gnu/libc-2.23.so
7f70edf0a000-7f70ee10a000 ---p 001c0000 103:02 48503925                  /lib/x86_64-linux-gnu/libc-2.23.so
7f70ee10a000-7f70ee10e000 r--p 001c0000 103:02 48503925                  /lib/x86_64-linux-gnu/libc-2.23.so
7f70ee10e000-7f70ee110000 rw-p 001c4000 103:02 48503925                  /lib/x86_64-linux-gnu/libc-2.23.so
7f70ee110000-7f70ee114000 rw-p 00000000 00:00 0
7f70ee114000-7f70ee12a000 r-xp 00000000 103:02 48503948                  /lib/x86_64-linux-gnu/libgcc_s.so.1
7f70ee12a000-7f70ee329000 ---p 00016000 103:02 48503948                  /lib/x86_64-linux-gnu/libgcc_s.so.1
7f70ee329000-7f70ee32a000 rw-p 00015000 103:02 48503948                  /lib/x86_64-linux-gnu/libgcc_s.so.1
7f70ee32a000-7f70ee49c000 r-xp 00000000 103:02 48508844                  /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21
7f70ee49c000-7f70ee69c000 ---p 00172000 103:02 48508844                  /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21
7f70ee69c000-7f70ee6a6000 r--p 00172000 103:02 48508844                  /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21
7f70ee6a6000-7f70ee6a8000 rw-p 0017c000 103:02 48508844                  /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21
7f70ee6a8000-7f70ee6ac000 rw-p 00000000 00:00 0
7f70ee6ac000-7f70f0b9e000 r-xp 00000000 103:02 8397140                   /usr/lib/x86_64-linux-gnu/libLLVM-3.8.so.1
7f70f0b9e000-7f70f0d9e000 ---p 024f2000 103:02 8397140                   /usr/lib/x86_64-linux-gnu/libLLVM-3.8.so.1
7f70f0d9e000-7f70f1053000 r--p 024f2000 103:02 8397140                   /usr/lib/x86_64-linux-gnu/libLLVM-3.8.so.1
7f70f1053000-7f70f1055000 rw-p 027a7000 103:02 8397140                   /usr/lib/x86_64-linux-gnu/libLLVM-3.8.so.1
7f70f1055000-7f70f107f000 rw-p 00000000 00:00 0
7f70f107f000-7f70f10a5000 r-xp 00000000 103:02 48503902                  /lib/x86_64-linux-gnu/ld-2.23.so
7f70f1290000-7f70f129b000 rw-p 00000000 00:00 0
7f70f12a1000-7f70f12a4000 rw-p 00000000 00:00 0
7f70f12a4000-7f70f12a5000 r--p 00025000 103:02 48503902                  /lib/x86_64-linux-gnu/ld-2.23.so
7f70f12a5000-7f70f12a6000 rw-p 00026000 103:02 48503902                  /lib/x86_64-linux-gnu/ld-2.23.so
7f70f12a6000-7f70f12a7000 rw-p 00000000 00:00 0
7fff6e842000-7fff6e864000 rw-p 00000000 00:00 0                          [stack]
7fff6e8fe000-7fff6e900000 r--p 00000000 00:00 0                          [vvar]
7fff6e900000-7fff6e902000 r-xp 00000000 00:00 0                          [vdso]
ffffffffff600000-ffffffffff601000 r-xp 00000000 00:00 0                  [vsyscall]
0  libLLVM-3.8.so.1 0x00007f70eec44d38 llvm::sys::PrintStackTrace(llvm::raw_ostream&) + 56
1  libLLVM-3.8.so.1 0x00007f70eec42fc6 llvm::sys::RunSignalHandlers() + 54
2  libLLVM-3.8.so.1 0x00007f70eec43129
3  libc.so.6        0x00007f70edd7f4b0
4  libc.so.6        0x00007f70edd7f428 gsignal + 56
5  libc.so.6        0x00007f70edd8102a abort + 362
6  libc.so.6        0x00007f70eddc17ea
7  libc.so.6        0x00007f70eddca37a
8  libc.so.6        0x00007f70eddce53c cfree + 76
9  clang            0x000000000099af67 clang::FrontendAction::CreateWrappedASTConsumer(clang::CompilerInstance&, llvm::StringRef) + 407
10 clang            0x000000000099c336 clang::FrontendAction::BeginSourceFile(clang::CompilerInstance&, clang::FrontendInputFile const&) + 4630
11 clang            0x00000000009703f6 clang::CompilerInstance::ExecuteAction(clang::FrontendAction&) + 262
12 clang            0x0000000000a152b3 clang::ExecuteCompilerInvocation(clang::CompilerInstance*) + 1987
13 clang            0x00000000006b3528 cc1_main(llvm::ArrayRef<char const*>, char const*, void*) + 2264
14 clang            0x00000000006affbc main + 6252
15 libc.so.6        0x00007f70edd6a830 __libc_start_main + 240
16 clang            0x00000000006b1969 _start + 41
Stack dump:
0.      Program arguments: /usr/lib/llvm-3.8/bin/clang -cc1 -triple x86_64-pc-linux-gnu -fsyntax-only -disable-free -disable-llvm-verifier -main-file-name AnnotationBase.cpp -mrelocation-model static -mthread-model posix -mdisable-fp-elim -fmath-errno -masm-verbose -mconstructor-aliases -munwind-tables -fuse-init-array -target-cpu x86-64 -dwarf-column-info -debugger-tuning=gdb -resource-dir /usr/lib/llvm-3.8/bin/../lib/clang/3.8.0 -D BITVECTOR_BIT_NUMBERING_MSB -D UT_DIRECT_TRACE_REGISTRATION -D J9_PROJECT_SPECIFIC -D JAVA_SPEC_VERSION=9 -D TR_HOST_X86 -D TR_HOST_64BIT -D BITVECTOR_64BIT -D LINUX -D TR_TARGET_X86 -D TR_TARGET_64BIT -D SUPPORTS_THREAD_LOCAL -D _LONG_LONG -D J9HAMMER -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//omr/include_core -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//omr/thread -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//omr/gc/include -I ../../compiler/trj9/x/amd64 -I ../../compiler/trj9/x -I ../../compiler/trj9 -I ../../compiler -I ../../omr/compiler/x/amd64 -I ../../omr/compiler/x -I ../../omr/compiler -I ../../omr -I ../.. -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//codert_vm -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//gc_include -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//include -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//gc_glue_java -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//jit_vm -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//nls -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//oti -I /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm//util -internal-isystem /usr/bin/../lib/gcc/x86_64-linux-gnu/5.4.0/../../../../include/c++/5.4.0 -internal-isystem /usr/bin/../lib/gcc/x86_64-linux-gnu/5.4.0/../../../../include/x86_64-linux-gnu/c++/5.4.0 -internal-isystem /usr/bin/../lib/gcc/x86_64-linux-gnu/5.4.0/../../../../include/x86_64-linux-gnu/c++/5.4.0 -internal-isystem /usr/bin/../lib/gcc/x86_64-linux-gnu/5.4.0/../../../../include/c++/5.4.0/backward -internal-isystem /usr/local/include -internal-isystem /usr/lib/llvm-3.8/bin/../lib/clang/3.8.0/include -internal-externc-isystem /usr/include/x86_64-linux-gnu -internal-externc-isystem /include -internal-externc-isystem /usr/include -w -std=c++0x -fdeprecated-macro -fdebug-compilation-dir /sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm/compiler/trj9 -ferror-limit 0 -fmessage-length 120 -fobjc-runtime=gcc -fcxx-exceptions -fexceptions -fdiagnostics-show-option -fcolor-diagnostics -load /sandbox/openj9-openjdk-jdk9/omr/tools/compiler/OMRChecker//OMRChecker.so -add-plugin omr-checker -x c++ ../../compiler/trj9/env/annotations/AnnotationBase.cpp
clang: error: unable to execute command: Aborted (core dumped)
clang: error: clang frontend command failed due to signal (use -v to see invocation)
clang version 3.8.0-2ubuntu4 (tags/RELEASE_380/final)
Target: x86_64-pc-linux-gnu
Thread model: posix
InstalledDir: /usr/bin
clang: note: diagnostic msg: PLEASE submit a bug report to http://llvm.org/bugs/ and include the crash backtrace, preprocessed source, and associated run script.
clang: note: diagnostic msg:
********************

PLEASE ATTACH THE FOLLOWING FILES TO THE BUG REPORT:
Preprocessed source(s) and associated run script(s) are located at:
clang: note: diagnostic msg: /tmp/AnnotationBase-db800e.cpp
clang: note: diagnostic msg: /tmp/AnnotationBase-db800e.sh
clang: note: diagnostic msg:

********************
linter.mk:154: recipe for target '../../compiler/trj9/env/annotations/AnnotationBase.cpp.linted' failed
make: *** [../../compiler/trj9/env/annotations/AnnotationBase.cpp.linted] Error 254
root@9280bacfa0b7:/sandbox/openj9-openjdk-jdk9/build/linux-x86_64-normal-server-release/vm/compiler/trj9#
```