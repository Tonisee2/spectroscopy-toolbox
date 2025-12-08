# Spectroscopy Toolbox
Spectroscopy-Toolbox is a python package to analyse the data for the Tartu Observatory Fibre-fed Echelle Spectrograph (TOFES) data. 
Ideally the toolbox can also be used for other datasets assuming the data format is similar to TOFES data.

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [Publication](#publication)

## Installation
This package is only tested on Ubuntu. You can install it by running the following command in your terminal:
```cmd
git clone https://github.com/Sandipan-Borthakur/spectroscopy-toolbox.git
```

## Usage
The toolbox currently contains six tools. Below is a description of each tool.

### Readout noise calculator (RON)
Select Readout noise calculator option from the Menu. The tool will ask you to upload either one or two bias files. 
Upload the file(s) and click **Calculate**. The tool will output the readout noise of your detector.

### Gain calculator
Select Gain calculator option from the Menu. This tool will ask you to upload two bias and two detector flat files. 
Upload the files and click **Calculate**. The tool will output the gain of the detector. Remember to upload detector 
flats and not spectral flats.

### Spectral resolution calculator
This tool calculates the spectral resolution of the spectrograph at different locations in the detector. The user needs 
to upload an extracted 2D lamp spectrum fits file and a wavelength solution which stores the information about the 
position of the lamp lines. The dimensions of the spectrum is (orders, pixels). The user can choose the number of 
equally spaced regions to divide the 2D spectrum by providing the value to the ndim parameter. For example, ndim = 3 
will divide the detector into 9 equally sized sub-regions. The tool calculates the spectral resolution in each 
sub-region by combining all the lamp lines.

### Wavelength solution generator
This tool is used to generate the wavelength solution for echelle spectrum. The tool requires a 2D lamp spectrum fits 
file which has dimensions of (orders, pixels). The tool displays the lamp spectrum with multiple panels with each panel 
displaying spectrum of each order. The user can switch between different panels (orders). Each panel displays the 
spectrum on the left hand side and a table on the right hand side. The user can select a region around a spectral line 
which will be highlighted in green and the code will identify the centre of the line by fitting a Gaussian. Once the 
user clicks **Add line** button, this identified line is added to the table. The user can then add the wavelength value 
of that line on the table. The parameters of the line can be edited on the table. The tool displays the identified line 
as a red line on the spectrum. The user is also allowed to not use the line by clicking a tickbox in the table. Once a 
number is edited in the table, the user can click the **Update** button, and it will update the table and the number 
displayed on the figure. Finally, the user can save the wavelength solution by clicking the **Save** button. The tool 
allows to load a previously built wavelength solution and the user can add/remove lines form the solution.

### Signal-to-noise calculator
This tool calculates the S/N of a 2D extracted spectrum which has dimensions of (orders, pixels). Each spectral order is
separated into each panel and the user can select a region on the spectrum and fit a polynomial to that region 
and the code calculates the S/N at that region. The user can provide a number to the polydeg parameter and click 
**Calculate** to estimate the S/N at that region. In case the parameter is left empty, the code assumes polydeg = 2.

### Continuum normalisation tool
This tool calculates the continuum of an unnormalised spectrum. The user needs to upload a spectrum and provides a value
 for the parameter **s**. The user can choose between three different methods of estimating the continuum - **spline**
(spline fitting), **polyynomial** (polynomial fitting) or **kernel** (kernel regression model). The parameter **s** for 
spline fitting and kernel regression model work as a smoothing parameter and for polynomial fitting it works as a degree
 of the polynomial. There is another parameter niter which defines the number of iterations to estimate the continuum 
which is user defined. The user can also mask regions which are not used to estimate the continuum, but it still 
calculates the continuum at those masked regions.

## Publication
This code is developed for the TOFES spectrograph data and is described in the upcoming paper - **tbd**.