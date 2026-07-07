# Lab 5 Reflection

### What aspects of programming did I learn about?
I learnt about working with asynchronous JavaScript and handling network request lifecycles. Instead of just firing off a fetch request and ignoring it, I learnt how to track its state and cancel it if it becomes outdated. It also helped me understand web performance better, especially how handling things properly on the client side stops the server from getting overloaded with useless requests.

### Did I learn anything new about JavaScript?
Yes, I learnt how to use `AbortController` and `AbortSignal` for the first time to stop active fetch calls. I also learnt that when a request gets cancelled, it throws a particular error, so I had to use a try/catch block with `error.name === 'AbortError'` to separate it from actual network failures. 

Finally, I got more practice using `encodeURIComponent()` to safely format user inputs into URL-encoded strings before making a POST request. 

### Assessment Questions

**1. Why is using an AbortController important when implementing a search-as-you-type feature? What specific bug or unwanted behavior does it prevent?**
It's important because network requests can finish in a random order depending on how fast someone types. It prevents a bug called a race condition, where an older search response (like for the letter "c") finishes *after* a newer search response (like for "cat"). If that happens, the old, wrong data overwrites the fresh results on the screen. Aborting the old request completely fixes this glitch.

**2. How does the browser inspector's Network tab visually indicate that a Fetch request was aborted?**
In the Network tab, an aborted request stands out because its status changes to `(canceled)` instead of showing a normal code like 200. The whole line for that request usually highlights in red or turns gray, and the horizontal waterfall loading bar cuts off short instead of completing.
