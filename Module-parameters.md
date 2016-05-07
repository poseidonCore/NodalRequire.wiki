#####RATIONALE  
Many browser-side requirers provide an environment with only `require`, `module`, `exports`.  

However, for many Node.js modules to work, they also require access to `__filename` and `__dirname`.  

NodalRequire will resolve the full address and then put the file name in `__filename` and the path leading up to the file name in `__dirname`. Some points to note about the canonical forms:  
* `__filename` includes the `.js` extension (but does not include an search tag).
* `__dirname` does not include a final `/`.
* These are all lower case. **Unlike node.js**, different modules of different casing resolve to the same module. This is because the web is largely case-insensitive and building in case sensitivity at this stage may make things harder rather than easier.
* `module.address` = `__filename`.  
