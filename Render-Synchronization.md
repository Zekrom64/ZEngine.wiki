Execution of commands submitted to render threads is handled by three types of synchronization primitives: **events**, **fences**, and **semaphores**.

**Events** allow for fine-grained control but have high overhead. Events can be signaled from command buffers with fine control over when they are to be signaled, or can be signaled from external code. Command buffers may also wait on events to complete before allowing later commands to execute.

**Fences** perform synchronization from render commands to external code; fences can be signaled on completion of all commands in a command buffer, but can only be wait on and reset by external code.

**Semaphores** control broad synchronization between command submissions and a few other operations such as presentation. Semaphores can be wait on to perform an operation (usually command submission) and can be signaled when an operation completes (usually command buffer completion). They cannot be controlled by external code.

In summary:
* **Events** should only be used for fine control when necessary
* **Fences** should be used to wait for GPU-side operations to complete
* **Semaphores** should be use to ensure correct submission order