# Signals

## `Property`

```
This module provides a custom signal system, similar to Roblox's events/signals, allowing synchronous and asynchronous callbacks, as well as waiting for events.

Key features:

1. **CreateSignal()**  
   - Returns a new Signal object with methods to connect callbacks, fire events, wait for events, and destroy the signal.
   
   **Methods:**
   - `Connect(callback)` – Adds a synchronous callback. It runs in order when the signal is fired.
   - `ConnectAsync(callback)` – Adds an asynchronous callback. It runs in its own coroutine immediately when the signal is fired.
   - `AddConstructor(callback)` – Adds a constructor function that transforms arguments before firing.
   - `Wait(timeout?)` – Pauses the current coroutine until the signal fires. Optionally can timeout.
   - `Fire(...)` – Fires the signal, calling all synchronous and asynchronous callbacks, and resuming any waiting threads.
   - `Destroy()` – Cleans up all connections, waiting threads, and marks the signal as destroyed.

   **Internal Properties:**
   - `SyncConnections` – Stores synchronous callbacks.
   - `AsyncConnections` – Stores asynchronous callbacks.
   - `WaitingThreads` – Stores threads waiting for the signal via `Wait`.
   - `FireQueue` – Queues events to be processed sequentially.
   - `Constructor` – Optional function that transforms arguments before firing.
   - `WasConnected` – Boolean indicating if any callback is connected.
   - `_Destroyed` – Boolean indicating if the signal has been destroyed.

2. **CreateReadOnlySignal(realSignal)**  
   - Returns a read-only wrapper around an existing signal.  
   - Only exposes `Connect`, `ConnectAsync`, and `Wait` methods to prevent firing or destroying the original signal.
```

## `Example`

```lua
local Signals = require("SignalModule")
local MySignal = Signals.CreateSignal()

local conn = MySignal:Connect(function(msg)
    print("Sync callback:", msg)
end)

MySignal:ConnectAsync(function(msg)
    print("Async callback:", msg)
end)

MySignal:Fire("Hello World") -- Both callbacks fire
conn:Disconnect() -- Disconnects the synchronous callback
```