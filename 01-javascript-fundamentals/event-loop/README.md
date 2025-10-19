# Event Loop Visualization

An interactive, step-by-step visualization of how the JavaScript Event Loop works.

## What You'll Learn

This tutorial visualizes how JavaScript handles asynchronous operations through the event loop mechanism. You'll understand:

- **Call Stack**: Where synchronous code executes
- **Web APIs**: Browser APIs that handle async operations (setTimeout, fetch, etc.)
- **Microtask Queue**: High-priority queue for Promises and async/await
- **Callback Queue**: Standard queue for setTimeout, setInterval, DOM events
- **Event Loop**: The mechanism that coordinates execution between all components

## Key Concepts

### Execution Order Priority

1. **Synchronous code** executes first (on the call stack)
2. **Microtasks** execute next (Promise callbacks, queueMicrotask)
3. **Macrotasks** execute last (setTimeout, setInterval, I/O)

### Why This Matters

Understanding the event loop helps you:
- Predict the order of async operations
- Debug timing issues in your code
- Write more efficient async code
- Avoid blocking the main thread

## Example Code

```javascript
console.log('Start');

setTimeout(() => {
  console.log('Timeout');
}, 0);

Promise.resolve()
  .then(() => console.log('Promise 1'));

console.log('End');
```

### Output Order
```
Start
End
Promise 1
Timeout
```

### Why This Order?

1. **"Start"** - Synchronous console.log executes immediately
2. **"End"** - Synchronous console.log executes immediately
3. **"Promise 1"** - Microtask queue processes before callback queue
4. **"Timeout"** - Callback queue processes after all microtasks complete

## How to Use

1. Open `index.html` in a modern browser
2. Click "Next →" to step through the execution
3. Watch how items move between components
4. Use "Auto Play" to see the full sequence
5. Click "Reset" to start over

## Interactive Features

- **Step-by-step navigation**: See exactly what happens at each line
- **Visual state tracking**: Watch items move between Call Stack, Web APIs, and Queues
- **Active code highlighting**: The current line of code is highlighted
- **Detailed explanations**: Each step includes a description of what's happening
- **Auto-play mode**: Sit back and watch the full execution

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

Requires JavaScript enabled. No build tools necessary - just open the HTML file!

## Technical Details

Built with:
- **Alpine.js** - Reactive state management
- **Vanilla CSS** - No framework dependencies
- **Terminal Neon** design system
- **Fira Code** font for that authentic developer aesthetic

## Related Concepts

After understanding the event loop, explore:
- Promises and async/await
- Web Workers
- requestAnimationFrame
- Performance optimization with the event loop

## Credits

Inspired by Lydia Hallie's JavaScript Visualized series and designed to help visual learners understand JavaScript internals.
