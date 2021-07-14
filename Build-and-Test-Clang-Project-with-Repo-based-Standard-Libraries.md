This page shows how to build and test clang project on Linux using the built repo compiler, repo-based standard C/C++ libraries.
# Prerequisite
The musl-repo libc library is built and installed in the `MUSL` directory. For example, `MUSL = ${HOME}/musl`.

The LLVM runtime libraries are built and installed in the `LLVM` directory following the [instructions](https://github.com/SNSystems/musl-prepo/wiki/Build-and-Test-Pstore-Write-Project-with-Repo-based-Standard-Libraries#build-llvm-runtime-libraries-using-musl-libc-library). For example, `LLVM = ${HOME}/LLVM`.

The llvm-project-prepo sources is checked out from git in the `LLVM_REPO` directory. For example, `LLVM_REPO = ${HOME}/llvm-project-prepo`.


# Install Clang Resource Headers 
```
$ cd $(LLVM_REPO)
$ mkdir build && cd build
$ cmake -G Ninja                                   \
        -DCMAKE_BUILD_TYPE=Release                 \
        -DLLVM_ENABLE_PROJECTS="clang;pstore"      \
        -DLLVM_TARGETS_TO_BUILD=X86                \
        -DLLVM_TOOL_CLANG_TOOLS_EXTRA_BUILD=OFF    \
        -DCMAKE_INSTALL_PREFIX=$(LLVM)             \
        ../llvm
$ ninja
$ ninja install-clang-resource-headers
```
# Build and Test Clang Project

Use the built repo compiler and the installed musl-prepo libc and LLVM runtime libraries to build the clang project.
```
$ cd $(LLVM_REPO)
$ rm -rf build_clang
$ mkdir build_clang && cd build_clang
$ cmake -G Ninja                                                     \
      -Dmusl=Yes                                                     \
      -Dlibcxx=Yes                                                   \
      -DCMAKE_BUILD_TYPE=Release                                     \
      -DLLVM_ENABLE_PROJECTS="clang;pstore"                          \
      -DPSTORE_ENABLE_BROKER=OFF                                     \
      -DLLVM_TARGETS_TO_BUILD=X86                                    \
      -DLLVM_TOOL_CLANG_TOOLS_EXTRA_BUILD=OFF                        \
      -DLLVM_ENABLE_PIC=OFF                                          \
      -DLLVM_ENABLE_PLUGINS=OFF                                      \
      -DLLVM_ENABLE_UNWIND_TABLES=OFF                                \
      -DCMAKE_TOOLCHAIN_FILE=$(LLVM_REPO)/llvm/utils/repo/repo.cmake \
      -DCMAKE_CXX_COMPILER=$(LLVM_REPO)/build/bin/clang++            \
      -DCMAKE_C_COMPILER=$(LLVM_REPO)/build/bin/clang                \
      -Dutils_dir=$(LLVM_REPO)/llvm/utils/repo                       \
      -Dllvm_install=$(LLVM)                                         \
      -Dmusl_install=$(MUSL)                                         \
     ../llvm
$ ninja clang
$ ninja check-clang
```

# Current Test Results

```
Testing Time: 44.61s
  Unsupported      :   680
  Passed           : 20342
  Expectedly Failed:    22
  Failed           :   342
```

There are 13 test failures which are caused by the the [weak_alias issue]( https://github.com/SNSystems/musl-prepo/issues/8) of environ global variable. The rest of tests failed since the bin/c-index-test project uses the `dladdr` function. The `dladdr` function is a programming interface to dynamic linking loader. Since we are targeted on the static standard C/C++ libraries build and not support dynamic linking yet, these tests are not supported yet.
