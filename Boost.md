The project uses Boost C++ Library, or more specifically, Boost Graph Library. At the time that the project was written, we used version 1.60.0, but since only a very small subset of the library was used, we expect there should not be any incompatibilities with future versions of the Boost library.

For a more complete reference to Boost Graph Library, [please refer to the following documentation](
http://www.boost.org/doc/libs/1_60_0/libs/graph/doc/table_of_contents.html).
For instruction on how to install Boost on UNIX-like system, [please refer to this guide](http://www.boost.org/doc/libs/1_60_0/more/getting_started/unix-variants.html).
However, if you are using OS X,
it is much simpler to install using Homebrew (install from [http://brew.sh/](http://brew.sh/)),
with the command
```console
> brew install boost
```

In OS X, as of 10.11.3 (El Capitan), the library is installed in
```console
/usr/local/Cellar/boost/1.60.0_1
```
but the files are symbolically linked in ``/usr/local/include`` and ``/usr/local/lib``, which should already be in $PATH.

### Starting out with Boost

Here is a short code just to make sure that Boost is installed properly, and also
to show some basic graph constructs using an adjacency list
([you can read more about it here]
(http://www.boost.org/doc/libs/1_60_0/libs/graph/doc/adjacency_list.html)).
The following code can be found inside ``cpp/tutorial`` directory.

```c++
// quickstart.cpp
#include <iostream>
#include <boost/config.hpp>
#include <boost/graph/adjacency_list.hpp>
#include <boost/graph/topological_sort.hpp>

int main(int, char**)
{
  // create an graph using an adjacency list
  boost::adjacency_list<> g(5);
  // add edges
  boost::add_edge(0,1,g);
  boost::add_edge(0,2,g);
  boost::add_edge(1,2,g);

  std::deque<int> topo_order;
  // sort topologically and put order in deque, then print it out
  topological_sort(g,std::front_inserter(topo_order));
  for(auto it = topo_order.begin(); it != topo_order.end(); it++){
    std::cout << *it << " ";
  }
  std::cout << std::endl;
}
```
The above code uses C++11 syntax, so to compile, you need to supply the appropriate
flag.
For example, using Xcode's g++ compiler (Apple LLVM version 7.0.2 (clang-700.1.81)),
to compile the above code, we use
```console
  g++ -std=c++11 -Wall quickstart.cpp
```
