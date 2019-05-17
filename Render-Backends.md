**Render backends** are how ZEngine abstracts rendering 3d graphics. Render backends target **render outputs**, which serve as methods to present graphics to the user (usually in the form of a window provided by GLFW). Render backends also provide methods for creating and destroying objects used in rendering. Objects returned by these methods then can be modified using methods provided in their interfaces, or can be used in recording **render work**.

The render system uses **render work** as an abstraction of how different rendering APIs perform operations. This render work is recorded into **command buffers** that can then be submitted as many times as needed or re-recorded if not read only. This format for performing operations is used for several reasons:
* It is possible to support on all current rendering APIs
* It better matches how instructions are natively sent to GPUs
* It _should_ give better performance on APIs that are more abstract (OpenGL)
* It is _required_ for lower-level APIs (Vulkan)
* It forces the programmer to consider the most efficient series of operations