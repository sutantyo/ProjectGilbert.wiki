The following wiki entry is a set of personal notes on how to use C++ together
with Node.js,
and was written as a partial summary of [the official guide found here.](https://nodejs.org/api/addons.html)
These notes will only cover the parts which are relevant to the project,
and may very well be outdated in the near future,
so be sure to give the official guide a quick glance.

Another source of tutorial can be found here:
http://www.benfarrell.com/2013/01/03/c-and-node-js-an-unholy-combination-but-oh-so-right/

In order to use C++ together with Node.js, you need to create Node.js Addons.
Node.js Addons are dynamically-linked shared objects that is written in C++ (or C),
which can be loaded on Node.js script using <code>require()</code>, just like a Node.js module.

** WARNING **  

From the official guide, since we are using V8 APIs and Node.js directly:
 It is important to understand that the V8 API can, and has, changed dramatically from one V8 release to the next
 (and one major Node.js release to the next). With each change, Addons may need to be updated and recompiled in order to continue functioning. 
 The Node.js release schedule is designed to minimize the frequency and impact of such changes but there is little that Node.js
 can do currently to ensure stability of the V8 APIs.

### Installation

The following steps assumes the use of MacOS, so please adjust accordingly if you are using
a different platform. The packages used at the time of writing are as follows:

* El Capitan 10.11.3
* npm version 3.3.12
* node v5.5.0
* Python 2.7.10
* node-gyp v3.3.0
* Xcode 7.2 (and possibly Command Line Tools)

I assume that everything is already installed apart from the
[node-gyp package](https://github.com/nodejs/node-gyp), so install it using
```
npm install -g node-gyp
```

### Hello World

The next step is to create a file `binding.gyp` in the project's root folder, containing
```javascript
{
  'targets': [
    {
      "target_name" : "addon",
      "sources" : [ "./cpp/source/source.cc" ]
    }
  ]
}
```
where `source.cc` is the source file for the addon, in `/cpp/source` folder (this is how I organised
the code). You can try the following Hello World source to test things out:

```cpp
#include <node.h>

namespace demo{
  using v8::FunctionCallbackInfo;
  using v8::Isolate;
  using v8::Local;
  using v8::Object;
  using v8::String;
  using v8::Value;

  void Method(const FunctionCallbackInfo<Value>& args) {
    Isolate* isolate = args.GetIsolate();
    args.GetReturnValue().Set(String::NewFromUtf8(isolate, "Hello world"));
  }

  // All Node.js Addons must export an initialization function with
  // the pattern
  void init(Local<Object> exports) {
    NODE_SET_METHOD(exports, "hello", Method);
  }
  NODE_MODULE(addon, init)

}  // namespace demo
```

To build the addon, first invoke
```
> node-gyp configure
```
The configure command will create a folder `build` containing the project build files,
particularly a Makefile and the target file (with extension `target.mk`).
Next, call
```
> node-gyp build
```
and this will add a `build\Release` folder and most importantly the `.node` file that you
need to include (the filename will be whatever was specified as target in the `binding.gyp` file).
To test the above code on Node.js, add the following lines:
```javascript
const helloworld = require('./build/Release/helloworld');
console.log(helloworld.hello());
```
