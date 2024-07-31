## TL;DR
>"Oh No! I've named the session 'math' instead of 'physics'!"

You are not to worry, you can change the session name and tag after using `flomo change` or `flomo ch`. But not the duration!
## More stuff
You have a few things to do:
1. Find the Session ID you want to change with `flomo t`. 
2. Run:

```bash
flomo ch [SESSION_ID] -t <new tag> -n <new name>
```

where you replace each of the items you want to replace.
### Example

I have a session:
![pre-change.png](assets/pre-change.png)

I want to rename the tag to `bruh` and name to `"not so bruh"`. 

I will run:
```bash
flomo-git ch 1sZ8mC -t bruh -n "not so bruh"
```

and you're done!

![compare-change.png](assets/compare-change.png)

--- 
### Next Up: [[config (cf)]]