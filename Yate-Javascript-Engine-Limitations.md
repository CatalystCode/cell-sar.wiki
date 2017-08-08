Below are some common patterns, syntax, and usage in ES6 JavaScript that do not work as expected in Yate's JavaScript implementation.

### 1: No floating point declarations

  ```
  var x = 1.2345;
  ```
    
  This seems to interrupt the state of the JavaScript parser, producing very misleading and seemingly unrelated errors.

### 2: No boolean short-circuiting for assignments

  ```
  var x = msg.IMSI || "";
  ```
 
  This will set `x` to a boolean value instead of acting like `var x = msg.IMSI == null ? "" : msg.IMSI;`

### 3: No object property access with dictionary syntax within an object declaration

   ```
   var x = {
      "a": subscriber.imsi,      // Yes!
      "b": subscriber["imsi"]    // No...
   };
   ```

   `x.a` will be set correctly, but `x.b`'s assignment will break JavaScript's execution without throwing any errors.

#### 3.5: No comma on final entry of Object definition.

   Legal in normal Javascript, but Yate's JavaScript interpreter doesn't like it

   ```
   var x = {
      "a": subscriber.imsi,      
      "b": subscriber.tmsi,    // leave this comma off
   };
   ```

### 4: No try...catch

   This javascript implementation does not support the `try...catch` structure.

### 5: JSON.stringify

   Normally, this will work, but any javascript objects with a dedicated underlying C++ module may not behave as expected.
   For example, the `Message` object's values will not be shown in the output unless they are added in the javascript environment.