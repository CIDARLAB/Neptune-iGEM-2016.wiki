# Runtime environments

## Java 

Our software libraries, Fluigi and uShroomMapper are written in Java. These libraries do the heavy lifting of translating the LFR to MINT designs and the generation of design layouts from the MINT device descriptions.

## Nodejs

Neptune is built as a express web server to allow for different usage scenarios.

# Software libraries

## uShroomMapper

Download the latest version of the [uShroomMapper](https://github.com/CIDARLAB/MuShroomMapper/releases) binary.

## Fluigi

A place and route tool for microfluidic devices. Fluigi takes a MINT file as input and strategically routes the features specified in the MINT into an optimized microfluidic design. Fluigi outputs the design in a series of visual formats: SVG files (which can be used to mill out the different layers of the microfluidic chip using a CNC mill), a JSON file (which can be used to visualize the microfluidic design with 3DuF), and EPS files (which can be used to build the chip using photolithography if the user so chooses).

## 3DuF

A CAD-like drawing web application. 3DuF can be used to manually draw a microfluidic design if the user wishes to bypass high-level specifications. 3DuF will then output SVG files (for CNC milling layers of the microfluidic chip) and a JSON file for later visualization and editing purposes. When used in the context of Neptune, 3DuF is leveraged to visualize the JSON output of Fluigi so that the user may control his or her microfluidic device intuitively through the Neptune interface.

