 * Reduce the code amount of OpenVX app using Pythonic API.

 * Using Exception Python mechanism and not VX_STATUS. The error codes VX_ERROR_XXX_YYY are turned into exceptions XxxYyyError and raised instead of returned.

 * Memory management: the Node will allocate the output image and not gone get it as input argument. For each vxXxxNode there is a Xxx() function that has only the input arguments of vxXxxNode. This function will create a 0x0 virtual image with color DF_IMAGE_VIRT for each of the output and inout arguments. Then it will call vxXxxNode and return the created images. Also, most non-image input arguments have been given default values and can be skipped.

* Normal python properties instead of the QueyXxx and SetXxxAttribute functions.

* The Graph objects are context manager that support the `with` statement as shown in the example below. It is not only a convenience to not have to pass the graph object around. It is required to allow us to use the syntax `out = in1 + in2` instead of `vxAddNode(graph, in1, in2, policy, out)`. The policy will be given a default value which can later be changed using `out.producer.policy = ...`.

* Add an early_verify param to the Graph constructor. If early_verify is True a partial verification will be performed as the nodes are created. This allows most errors to be detected at this time and raised as exceptions. The tracebacks of those exceptions will point to the line producing the erroneous node. This simplifies debugging a lot. Can this be implemented by calling verify after each added node? Or could we use the log callback as sugested on the openvx forum: 

        You have a way to get some messages from the OpenVX implementation: you can register a log callback with     
        vxRegisterLogCallback. The messages are not standardized, but an OpenVX implementation can return more 
        detailed information about error. The callback gets as parameter the reference of an object that will, in 
        most of cases, be the object causing the issue.

  We'll need to keep track of where (.py file and line number) each node was created.

* The Image objects have width, height and color properties than can be adjusted at any time before the verification phase. 

* Image objects have a force() method that will turn a virtual image into a normal fully allocated non-virtual image.

* Image objects that have been passed as an output or inout parameter of a node have a producer property that refers to this node. It can be used to access a node object even if only it’s outputs are available (which would be the typical case when using this API).

* For each VX_CHANNEL_X the Image object has a channel_x property that will create a ChannelExtractNode and return it’s virtual output images.

* A lot of the python special methods (`__add__`, `__mul__`, ...) are Implemented on the Image objects to allow numpy style expressions to be used to create nodes.

* Numpy integration: simple interface for passing data (Images, LUT, Distribution, ...) to/from ndarray's with as little copying as possible. 

As an example here is a graph that calculates the squared magnitude in a 32 bit unsigned image:


    from pyvx import *

    with Graph() as g:
        img = Image(640, 480, DF_IMAGE_UYVY)
        dx, dy = Sobel3x3(img.channel_y)
        mag = dx*dx + dy*dy
        mag.color = DF_IMAGE_U32
        mag.force()
    g.verify()
    g.process()

`Kernel` class for creating extention modules with user kernels using something like this:

        from pyvx import Kernel, vx, Publisher, InParam, OutParam

        class MyKernel(Kernel):
            name = "com.example.mykernel"
            enum = vx.KERNEL_BASE(vx.ID_DEFAULT, 42)
            params = [InParam(vx.TYPE_IMAGE, vx.PARAMETER_STATE_REQUIRED),
                      InParam(vx.TYPE_IMAGE, vx.PARAMETER_STATE_REQUIRED),
                      OutParam(vx.TYPE_IMAGE, vx.PARAMETER_STATE_REQUIRED)]  

            def kernel(self, node, parameters):
                pass

            def input_validate(self, node, index):
                pass

            def output_validat(self, node, index, meta):
                pass

            def initialize(self, node, parameters):
                pass

            def deinitialize(self, node, parameters):
                pass

        PublishKernels = Publisher(locals())

