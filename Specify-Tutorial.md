# Liquid Flow Relations (LFR) Tutorial

**Sample LFR File**

![](https://files.slack.com/files-pri/T0NUNTHD0-F2RLTNY9M/pasted_image_at_2016_10_19_07_10_pm.png)

Going line by line:

## 1 Every LFR file starts with a module line:

**_module[module name]([inputs and outputs]);_**

_[module name]_

Whatever the user would like to name their module. No spaces.

_[inputs and outputs]_

_finput_ : Flow inputs of the design. These correspond to ports where fluids flow into the chip. Flow inputs (eg fi1) can be named however user desires. No spaces in names. Must have comma after each flow input.

_cinput_ : Control inputs of the design. These correspond to ports where pumps control valve states from. Flow inputs (eg ci1) can be named however the user desires. No spaces in names. Must have comma after each control input.

_foutput_ : Flow outputs of the design. These correspond to ports where fluids flow out of the the chip. Flow ouputs (eg fo1) can be named however the user desires. No spaces in names. Must have comma after each flow output, with the exception of the final output.

##2 Most LFR files will define a list of Channels

_fchannel [flow channels];_

_flow channels_ : These define the connections between each flow layer microfluidic component. channels can be named however the user desires, with commas deliminating each. No spaces in names.

##3-5 Assigning channels as relations between previous flows:

_assign [output channel] = [microfluidic relations between input channel(s);_

_[output channel]_ : the channel which you are defining as the result of the relation between input channel[s]. Must be either a previously defined channel, or an output (if this is the final output of the microfluidic)

_microfluidic relations between input channel(s)_ : 

 