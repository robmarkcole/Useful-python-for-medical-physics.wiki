Edit of https://github.com/robmarkcole/Useful-python-for-medical-physics/blob/master/py3ddose%20analysis%20of%20EGSnrc%20data/test_3DDose_RC.ipynb

Use https://github.com/christopherpoole/3DDose to load .3ddose file produced by dosxyznrc. File produced by example air_bone_interface_example in sample data at https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2016.

    import numpy as np
    import py3ddose as py3ddose
    import matplotlib.pyplot as plt
    %matplotlib inline

    data = py3ddose.DoseFile('RC_air_bone_interface_example.3ddose') # load data, print data shape
    (20, 21, 21)

Get axis and add to slice plot of data

    x_min = data.positions[0][0]
    x_max = data.positions[0][-1]
    y_min = data.positions[1][0]
    y_max = data.positions[1][-1]
    plot_extent=[x_min, x_max, y_min, y_max]
    plot_extent

    [0.0, 10.0, -5.25, 5.25]

    z_slice = 10

    plt.imshow(data.dose[:,:,z_slice], extent = plot_extent)  

![](https://github.com/robmarkcole/Useful-python-for-medical-physics/blob/master/py3ddose%20analysis%20of%20EGSnrc%20data/markdown/output_7_1.png)

Save plane as a text file for visualisation e.g. using imageJ using file > import text

    np.savetxt('data_plane.txt', data.dose[:,:,z_slice])  

Take a profile through the data.

    plt.plot(data.dose[10,:,10])  # 1d plot of profile

![](https://github.com/robmarkcole/Useful-python-for-medical-physics/blob/master/py3ddose%20analysis%20of%20EGSnrc%20data/markdown/output_9_1.png)