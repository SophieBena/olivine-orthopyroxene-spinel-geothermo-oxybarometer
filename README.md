# Olivine-Orthopyroxene-Spinel geothermo-oxybarometer V15

Welcome! This project uses the olivine-spinel geothermometer (Jianping et al., 1995) and olivine-orthopyroxene-spinel geo-oxybarometer (Sack and Ghiorso, 1991a,b, 1994a,b,c). The calculators in the Jupyter notebook are built upon the ThermoEngine package from the ENKI project.

Instructions for using the Jupyter notebook:
1. Download the 'oos_input.xslx' file. This file is where you will add both the chemical data and calculation conditions (i.e. pressure, and temperature if you previously calculated it). 
2. In 'oos_input.xslx' you will find four rows of example data from an olivine-gabbroic shergottite. You can label the rows (column B) however you wish. In columns C - L add in the oxide data for spinel (in weight %). In M - U add data for orthopyroxene, and in V - AD add in data for olivine. All compositional cells (C - AD) require a value. If you do not have a value, for example you did not measure P2O5 in olivine, put a 0 in that cell. 
3. Add in calculation conditions. In cell AJ add the pressure (in bars) that the minerals formed at. Cell AK allows you to input a temperature (in kelvin) to use for the geobarometry calculations, if you do not have a previously determined temperature you would like to use just leave this blank and the notebook will calculate a temperature for you. 
4. Go back to GitLab click the 'launch binder' tab near the top of the page, which will take you to repository interface. Please note that it can take a few minutes for binder to launch the first time you use it on your device, so be patient!
5. Once launched, you will be brought to the ENKI-portal project page. You will likely get an error saying 'Directory not found', which you can dismiss. Then, hit the green button at the bottom of the screen called 'Close this screen', to be taken to the Jupyter notebook.
6. You are now in Jupyter Lab! The main screen in front of you is the 'Launcher', this is where the notebook will appear. To the left of this, you will see a folder titled 'work', open this folder. There will be four files in the folder, double-click the one titled 'oos-excel.ipynb' - this is the Jupyter notebook of interest.
7. Before running the notebook, you will need to upload your version of oos_input.xslx to Jupyter Lab. To do this, go back to the left panel where you launched the notebook from, and hit the third button from the left with the upwards facing arrow symbol (if you hover over it, it will say 'Upload files'). You will get a pop-up asking you if you want to overwrite the oos_input file that already exists, say yes.
8. Go back to the notebook tab - its time to run it! To do so, hit the play button in the tab at the top (it looks like an arrowhead). If you hover over the symbol it will say 'Run the selected cells and advance'.
9. Scroll to the bottom, and hit the 'Upload' button. Navigate to your oos_input.xslx file and select it. Hit continue.
10. The calculators are now running! Once complete, a file called 'oos_output' will appear in the left pane, download it to view the results!


If you use the results derived from this app in publications, please cite it using the DOI badge indicated.


The olivine-spinel geothermometer is used to calculate the temperature, the pressure of formation is inputted by the user, and the oxygen fugacity is calculated using the Olivine-Orthopyroxene-Spinel geo-oxybarometer.

The equations used in this notebook include:

Olivine-Spinel geothermometer (Jianping et al., 1995)

T°K=((4250×Y_Cr^Spl )+1343)/((ln_Kd^0)+(1.825×Y_Cr^Spl)+0.571) (Eq. 10)

  Where:
  
      T°K = Temperature in Kelvin
    
      Y_Cr^Spl = mole fraction of Cr in spinel [Cr/Cr+Al+Fe^3+]

      ln_Kd^0 = ln_Kd - 2(Y_Fe3+^Spl) (Eq. 9)

        Where: 
    
          ln_Kd = ln(((X_Mg^Ol)(X_Fe^Spl))/((X_Fe^Ol)(X_Mg^Spl))) (Eq. 2 from Fabries, 1979)
    
          X_Mg^Ol = mole fraction of Mg in olivine [Mg/Mg+Fe]
    
          X_Fe^Ol = mole fraction of Fe in olivine [Fe/Mg+Fe]
 
          X_Mg^Spl = mole fraction of Mg in spinel [Mg/Mg+Fe]
 
          X_Fe^Spl = mole fraction of Fe in spinel [Fe/Mg+Fe]
 
          Y_Fe3+^Spl = mole fraction of Fe3+ in spinel [Fe3+/Cr+Al+Fe3+]
    
    
 
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gl/SophieBenaroya%2Folivine-opx-spinel-geothermo-oxybarometer/HEAD)