**Framebuffers** store a set of image attachments that are rendered to, including:
* _Color attachments_, which can have colors output from a fragment shader blended with it
* A _Depth/Stencil attachment_, which can store a fragment's depth value and a stencil buffer value
* _Input attachments_, if supported, which allow limited reading of the framebuffer
The framebuffer however, does not map each of its attachments to a specific purpose, it only stores the set of all attachments that can be used.

**Render passes** are used to map the attachments of a framebuffer to their specific purposes. Render passes are divided into several _subpasses_ which each have their own attachment mappings. They also describe if an attachment should be preserved between subpasses, and allow for describing a global memory dependency between subpasses. Render passes also contain a set of attachment mappings which give detail on what attachments are allowed and how they will be used at the beginning and end of the render pass, giving store and load operations (including clearing the elements of an attachment to a specific value).

Framebuffers (and pipelines) are created with a render pass that is used to describe the general layout of attachments, and can be used with render passes if they are compatible. Render passes are compatible if they are identical, with the only exceptions being:
* Attachment mapping may change, if the different attachments have the same format and sample count
* Attachment usage may have different initial and final layouts, and load and store operations
* If a different number of attachment mappings is used, the pass with the smaller number of attachments must have them explicitly marked as unused.