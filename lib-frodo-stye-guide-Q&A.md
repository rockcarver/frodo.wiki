## On Imports
### Why are bindings prefixed with a dollar `$`
JavaScript keywords such as `import` and `export` have been greedily snatched up by the language so when the time comes, and we to define import or export functions, we can either choose to be specific or short and snappy.
`importScript` seems a little redundant when the file it comes out of is called "scripts.js".

Lib-frodo folder philosophy should always be as flat and transparent as possible, context is given to functions by their filenames and folders, this has always been the case in computing and it should not change. Therefore `import { import } from "lib-frodo/src/bindings/scripts"` is going to be desirable but also it clashes with JavaScript, we need the dollar to create a valid name, and we cant use **_** because that usually means private, so looking towards other libraries, Vue.js, and a few others, use **$** to signify public function explicitly.

### Why would I import a singular binding?
You can import lib-frodo like this for just a signle binding
```js 
import { import } from "lib-frodo/src/bindings/scripts"
```

_or_ 

Alternatively, you can import lib-frodo like this for all of lib-frodo, this is like wanting a banana and getting the entire rainforest! 🍌 That might apply to you if you are working on a client that interacts with all of lib-frodo such as a CLI tool 
```js 
import { scripts } from "lib-frodo/src"
```
and call like this:
```js 
scripts.import
```


### Why are bindings prefixed with a dollar `$`