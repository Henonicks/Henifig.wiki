You don't actually have to write a line of code to see how the library
interprets a file! That is, if you don't count Bash commands as code.

In the root directory of this project there's one called `test`. Enter it.
Now, you need to compile the code inside, so first create a build directory:
```
mkdir build
cd build
```
And compile!
```
cmake ..
make -j
```
Now, whenever you want to see what the library thinks is inside a config, simply
execute the newly generated `cfgtest` file with the argument being the path to a
file.

**NOTE:** if your location differs from that of `cfgtest`, the relative location of
the config file will depend on your location. For example:
```bash
./cfgtest ../test.hfg
./build/cfgtest test.hfg
```
The commands above open the same file.

Now, what does all of this mean? Consider the following file:

```hfg
/decl\
/hello\   | "Hello, " "World!"
/map{
  $"I will" | ["rise"],
  $"1" | 2
}\
```
And the following output:
```
---
 /decl\ 
 /hello\   | "Hello, " "World!" 
 /map{ 
   $"I will" | ["rise"], 
   $"1" | 2 
 }\ 
---

----
`decl` | ``
`hello` | `"Hello, ""World!"`
`map` | `{"I will"|["rise"],"1"|2}`
----

-------
<declaration>
string(Hello, World!)
map{
  key(1) | unsigned(2)
  key(I will) | array[
    string(rise)
  ]
}
-------
```
Each part of the output is divided with `-` signs:

- The first part shows what the content looks like after all the comments are dropped.

- The second part shows the variable names along with what the content looks like before it gets turned into C++-readable values.

- The third part shows what the values and their types are.

If you launch the program without any launch options, chances are, it's going to instantly crash.
That's because, by default, it looks for a file called `../test.hfg` which is present in the repository.
Although if you have that file and its content differs from the project's test file, you're going to see
the results of some unnecessary tests.