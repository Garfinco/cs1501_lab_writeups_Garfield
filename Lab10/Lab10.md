# Lab 10 - Garfield Zhang

## Solution
```
/**
 * @param {Array<Function>} functions
 * @return {Promise<any>}
 */
var promiseAll = function(functions) {
    return new Promise((resolve, reject) => {
        const results = new Array(functions.length);
        let resolved = 0;

        // no promise to be resolved/catch
        if (functions.length === 0) {
            resolve(results);
            return;
        }

        // like a for loop
        functions.forEach((fn, i) => {
            fn()
                .then(value => {
                    results[i] = value;
                    resolved++;

                    // only resolve when all the promises are resolved
                    if (resolved === functions.length) {
                        resolve(results);
                    }
                })

                // return the first rejection 
                .catch(reject);
        });
    });
};

/**
 * const promise = promiseAll([() => new Promise(res => res(42))])
 * promise.then(console.log); // [42]
 */

```


### Explain
    The hardest part is understanding how promise work and how to write in JavaScript but after I figure it out it is pretty straight forward.

    The main part is the forEach loop it will saved all resolved promise's value into the results[] and go to the next one till it resolves the last promise.

    Then at any moment we reject a promise we will catch it and return that reject value and ignore all previous resolved value.

## Time and Space Complexity
### time: 
O(n)
   

### Space
O(n) 