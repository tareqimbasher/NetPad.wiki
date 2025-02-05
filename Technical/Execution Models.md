## Execution Models

An `ExecutionModel` is responsible for the running of a script in NetPad. It typically involves multiple steps, such as:
- Parsing and compiling user code
- Collecting all necessary dependencies (assemblies, binaries, etc.)
- Running the script and displaying output and errors to the user

As NetPad has evolved, three different execution models have been introduced:

---

### 1️⃣ **InMemory Model**

The `InMemory` model executes compiled script assemblies directly within the NetPad process (in-memory). It was the first execution model built but quickly became insufficient due to several limitations:

1. **Stopping scripts reliably is difficult.**  
   Since the script runs within the same process, there is no guaranteed way to stop a script running on a separate thread. If a user requests to stop a script, there may be cases where the script doesn’t stop, and the only way to terminate it is to stop the entire NetPad process — which is not practical.

2. **Memory management issues.**  
   There is no reliable way to unload script assemblies (and their dependencies) from memory once loaded. As a result, NetPad’s memory usage will continue to grow during a session, effectively causing a memory leak.

---

### 2️⃣ **ExternalProcess Model**

The `ExternalProcess` model was introduced to address the issues with the `InMemory` model. In this approach, NetPad compiles the script assembly but executes it in a **dedicated external process**. The external process starts, runs the script, and then exits upon completion. While this solved the previous issues, it introduced new challenges:

1. **No persistent cache across script runs.**  
   Since the external process exits after every script execution, there is no way to maintain persistent cache data across runs. This made it difficult to store and retrieve state between executions.

2. **Inefficient lazy loading for navigation properties.**  
   In scenarios where users need to load navigation properties in `Dump` output, the `ExternalProcess` model required starting a **new process each time** to load the requested data, resulting in slow performance.

3. **Slow startup for scripts using Entity Framework.**  
   When a script uses **Entity Framework**, the data model must be initialized when the process starts. Since the external process exits after each run, this initialization happens on every execution, adding a **2-5+ second delay** depending on the model size. This significantly impacts the user experience.

---

### 3️⃣ **ClientServer Model**

The `ClientServer` model is the newest execution model. It introduces a long-lived process called the **`script-host`**, which is started for each script and kept alive and reused for multiple script runs.

The `ClientServer` model solved the issues from the previous model.

1. **Persistent cache across script runs.**  
   The `script-host` process remains active after a script completes, allowing scripts to store and retrieve data across different runs without the need to reinitialize everything.

2. **Efficient lazy loading for navigation properties.**  
   Because the `script-host` process stays alive, lazy loading in `Dump` output is now feasible. The `script-host` can retrieve the requested data without having to start a new process each time.

3. **Improved performance for scripts using Entity Framework.**  
   The `ClientServer` model eliminates the need to recompile the Entity Framework data model on every script run, significantly reducing execution time for database-related scripts.


#### `script-host` Lifetime

The `script-host` process is started the first time a script is run. Every script gets its own `script-host` process. A `script-host` process will remain running and reused for consecutive script runs until it needs to be terminated or restarted. This happens when:

- The user stops a running script. The `script-host` process will be terminated, as that is the only way to guarantee script code will be stopped.
  - It is planned to provide a `CancellationToken` to user code that will be cancelled when the user clicks the stop button. This gives user code the oppurtunity to end gracefully and the `script-host` process to remain running.
- `script-host` dependencies have changed or have been updated, this happens if:
  - The user changes the .NET version for a script. The `script-host` must be restarted to run on a different .NET runtime.
  - The user changes the data connection for a script, or makes changes to a connection that causes it to be rescaffolded, or manually rescaffolds.
- The user sets the `Util.RestartHostOnEveryRun` property to `true`

When a `script-host` process is restarted `Util.Cache` will be empty again.