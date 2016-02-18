The following wiki entry is a set of personal notes on how to use C++ together
with Node.js, derived [from the official guide found here.](https://nodejs.org/api/addons.html).
In order to use C++ together with Node.js, you need to create Node.js Addons.
Node.js Addons are dynamically-linked shared objects that is written in C++ (or C),
which is loaded to Node.js using <code>require()</code> just like a Node.js module.

Another source
http://www.benfarrell.com/2013/01/03/c-and-node-js-an-unholy-combination-but-oh-so-right/


The package to use

https://github.com/nodejs/node-gyp

### Hello world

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
    args.GetReturnValue().Set(String::NewFromUtf8(isolate, "world"));
  }

  // All Node.js Addons must export an initialization function with
  // the pattern
  void init(Local<Object> exports) {
    NODE_SET_METHOD(exports, "hello", Method);
  }
  NODE_MODULE(addon, init)

}  // namespace demo
```



### Installation
