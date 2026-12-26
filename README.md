# 1_MTI_6500
Set of scenarios for simulation of an autonomous drone
Program execution procedure:

1. This Python program works properly only with the Win 8, Win 10 or Win 11 computers or the Apple Silicon M1, M2, M3 or M4 Mac computers, or the Mint Cinnamon, Winux or Wupreso Linux computers. If your Windows, Mac or Linux computer runs in a version other than those mentioned, then the operation of this Python program is not guaranteed (even if it is still possible that it works). 

2. If you are using a computer with one of the Windows, Mac or Linus versions mentioned above, then make sure that the Python application version 3.10 or later (downloadable from the official Python website) is installed on it. 

3. Install the following Python libraries (easier using the JupyterLab or Visual Studio/ Jupyter build environment (IDE), but could work with other IDEs as well):
 - << Matplotlib >> by executing ''pip install matplotlib'' code.
 - << numpy >> by executing the code ''pip install numpy''.
 - << scipy >> by executing the code ''pip install scipy''.
 
 Note: If you do not have the Microsoft Excel software installed on your computer, then you will need to install << openpyxl >> which is a Python library that allows you to read and write modern Excel files (.xlsx, .xlsm) without having to install Microsoft Excel.

4. Unzip the folder << 1_MTI-6500 >>.

5. Copy the unzipped version of the folder and paste it on your computer’s hard drive (C:), preferably somewhere on the hard drive where the path is not too long. An example of a short path to paste this folder is: cd C:\Program Files\1_MTI-6500.

6. Open the command prompt terminal if your computer is a Windows-based system, or an equivalent terminal if your computer is not a Windows-based system.

7. From the terminal, navigate to the << 1_MTI-6500 >> directory. For example: cd C:\1_MTI_6500 .

8. Run either the << main_out.py >> program using the following command: " python main_out.py " to display the drone's actual flight path only or << main_in_out.py >> program using the following command: " python main_in_out.py " to display both the drone's initially planned flight path versus actual flight path.  

9. Choose one of 6 flight scenarios for which you want to imulate and analyze the performance of the drone model.

Expected results: 
- Display of all messages and data transmitted between the internal modules of the system on the one hand, and between the drone and the Ground Control Center (CCS) on the other.
- The 2D graph of the simulated trajectory, seen from the XY plane, will be displayed.
- The 2D graph of the simulated trajectory, seen from the YZ plane, will be displayed.
- The 2D graph of the simulated trajectory, seen from the XZ plane, will be displayed.
- The 3D graph of the simulated trajectory, seen from XYZ space, will be displayed.
