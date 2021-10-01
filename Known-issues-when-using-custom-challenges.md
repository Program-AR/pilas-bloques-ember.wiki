## On importing

### Error: Assertion Failed: The id _(challenge id)_ has already been used with another 'desafio' record.

The challenge id defined on the challenge.json is already being used by an already loaded challenge. This could happen because of using a number as the custom challenge id, which would likely conflict with a preexisting challenge, or because of trying to load the same custom challenge twice in the same browser session. The latter is a bug that should be solved, but meanwhile refreshing the site should solve the problem.

## On loading (in the browser console)

### Uncaught (in promise) ReferenceError: CustomScene is not defined

The pilas-bloques-exercises dependency needs to be manually updated. Should be solved before anyone gets to read this.