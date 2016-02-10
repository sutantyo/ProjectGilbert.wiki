The project uses Boost C++ Library, or more specifically, Boost Graph Library. At the time that the project was written, we used Version 1.60.0, but since only a very small subset of the library was used, we expect there should hardly be any incompatibilities with future versions of the Boost library.

For a more complete reference to Boost Graph Library, [please refer to the following documentation](
http://www.boost.org/doc/libs/1_60_0/libs/graph/doc/table_of_contents.html).
For instruction on how to install Boost on UNIX-like system, [please refer to this guide](http://www.boost.org/doc/libs/1_60_0/more/getting_started/unix-variants.html),
but if you are using OS X,
it is much simpler to just use Homebrew [http://brew.sh/](http://brew.sh/), with
```console
> brew install boost
```

In OS X, as of 10.11.3 (El Capitan), the library is installed in
```console
/usr/local/Cellar/boost/1.60.0_1
```
but the files are symbolically linked in ``/usr/local/include`` and ``/usr/local/lib``, which should already be in $PATH.

## Starting out with Boost

Here is a short code just to make sure that Boost is installed properly.

The compiler used is Apple LLVM version 7.0.2 (clang-700.1.81) which comes with Xcode.

For convenience, I have placed these example files in `cpp/tutorial/`.

http://www.boost.org/doc/libs/1_60_0/libs/graph/doc/adjacency_list.html

```c++
#include <iostream>
#include <boost/config.hpp>
#include <boost/graph/adjacency_list.hpp>
#include <boost/graph/topological_sort.hpp>

int main(int, char**)
{
  boost::adjacency_list<> g(5);
  boost::add_edge(0,1,g);
  boost::add_edge(0,2,g);
  boost::add_edge(1,4,g);
  boost::add_edge(2,3,g);
  boost::add_edge(3,4,g);

  std::deque<int> topo;
  topological_sort(g,std::front_inserter(topo));

  for(auto it = topo.begin(); it != topo.end(); it++){
    std::cout << *it << " ";
  }
  std::cout << std::endl;

}
```
