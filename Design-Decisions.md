1. Making Modal a modular function that I can import to other components:
   reason: it's used by at least three different components so it's quite flexible to make it a modular function and import it when necessary. It keeps the code DRY.

2. Make the splash page and home page the same route and use AuthRoute and ProtectedRoute to differentiate them.

3. user lifecycle method componentWillUnmount to clear errors.

