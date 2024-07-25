# JavaScript ESM
Well, you can certainly use npm modules, but with 99% probability\
they will not work correctly. This is because JointJS is built on\
GraalJS and it is not backward compatible with Node.JS, i.e. it doesn't\
have most of the features from Node.JS. Anyway, nobody forbids\
you to use modules from [npmjs](https://npmjs.com).\
I'll say more - our main module (@joint-js/modules) is distributed\
via npm, but that's only because it mostly contains interfaces\
and classes, for backward compatibility with Java classes, etc.\
In general, our plugin functionality is built on\
our npm module - [@joint-js/modules](https://www.npmjs.com/package/@joint-js/modules).

# Java
In addition to esm, you can get classes directly from Java.\
To get a Java class you need to use **Java.type()** method\
Example:
```ts
import JavaObject from “@joint-js/modules/classes”;

const server: JavaObject = Java.type(“org.bukkit.Server”);
```

You can read more [here](https://www.graalvm.org/latest/reference-manual/js/JavaScriptCompatibility/)