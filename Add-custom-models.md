### Adding models
In FastPathology, we have made a simple way of adding and deploying custom CNN models. Adding models can be done from the menu bar -> Add Models -> select which model/file to import. Multiple files can be imported simultaneously. If a model has multiple files, or if multiple formats exists, only one of the files needs to be selected. All other corresponding files will be imported based on the file name. It assumes that all files of a model are in this format some_model_name.*, where * could be any the formats: pb (TensorFlow), uff (TensorRT), bin, xml, mapping (OpenVINO), h5 (Keras Python), txt (model configuration file). However, h5 is not supported currently. When the model is added, the files will be stored in /path_to_home/fastpathology/data/Models/

### Model configuration file
To make model deployment generalizable, FastPathology assumes that all models have a corresponding **model configuration file**. This file contains model-specific details, e.g. model input size, output size, input/output node names, etc. It also contains information about what to name the model in the software (current FastPathology assumes that this name is unique), as well as which colors to use for each class, and a lot more. This is an example of how such a text file might look like:
> model_name:high_res_nuclei_unet <br/>
> name:nuclei_unet <br/>
> task:Segment Nuclei <br/>
> problem:segmentation <br/>
> resolution:high <br/>
> magnification_level:10 <br/>
> batch_size:1 <br/>
> input_img_size_x:256 <br/>
> input_img_size_y:256 <br/>
> nb_channels:3 <br/>
> nb_classes:2 <br/>
> input_node:input_1 <br/>
> output_node:conv2d_26/truediv <br/>
> class_colors:0,0,0;0,255,255 <br/>
> class_names:Other;Nuclei <br/>
> interpolation:1 <br/>
> batch_process:2 <br/>
> scale_factor:1.0f/255.0f <br/>
> cpu:0 <br/>

This is actually the text file which follows with the high-resolution nuclei segmentation model made available in the test data.

It is possible to set these parameters from the GUI, when in **advanced mode**, when running a method from the Process section. By default FastPathology is in **Clinical mode**, but clicking the button on the bottom left gives the option to change mode. It can also be set from the menu bar -> Edit -> change mode.

**NOTE:** Some of the parameters are **binary**, which means that they only support two states: 0 or 1. These are: interpolation and cpu. 
