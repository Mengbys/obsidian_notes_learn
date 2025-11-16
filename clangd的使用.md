# clangd的使用

需要配合 `compile_flags.txt`或者 `compile_commands.json`使用，对于小项目，放在项目根目录就行了。`complie_flags.txt`里面放一些 `clang`编译选项就行了，比如 `-std=c++11`下面是一个例子。

```
-std=c++11
-I
libwidget/include/
```

`-I libwidget/include/`是两个参数，所以放在两行。

***但是***，这种方法存在一个问题。使用LSP的 `go to definition`无法正常跳到 `.c`文件中。解决方法是使用 `compile_commands.json`进行配置。`compile_commands.json`可以通过工具生成。对于使用 `make`构建的小型工程，可以用 `bear`工具生成 `compile_commands.json`。下面是使用例子。

```
$ make clean
$ bear -- make
```

---

## REF

https://clangd.llvm.org/
https://github.com/rizsotto/Bear
https://neovim.discourse.group/t/clangd-lsp-jump-to-definition-takes-me-to-h-file/2153