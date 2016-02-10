The project uses Boost C++ Library, or more specifically, Boost Graph Library. At the time that the project was written, we used Version 1.60.0, but since only a very small subset of the library was used, we expect there should hardly be any incompatibilities with future versions of the Boost library.

For a more complete reference to Boost Graph Library, [please refer to the following documentation](
http://www.boost.org/doc/libs/1_60_0/libs/graph/doc/table_of_contents.html). For instruction on how to install Boost on UNIX system, [please refer to this guide](http://www.boost.org/doc/libs/1_60_0/more/getting_started/unix-variants.html), whereas if you are using OSX, it is much simpler to just use Homebrew [http://brew.sh/](http://brew.sh/), using the command
```console
> brew install boost
```