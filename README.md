Program execution procedure
----------------------------------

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


8. Run the << main.py >> program using the following command: " python main.py " 


9. First, choose each of the flight scenarios #1 thru #6 (one scenario at a time) to train the drone model about how to make decisions on every possible incident in flight.


10. After executing at least once each of the first six scenarios of drone training, the user can then run again the << main.py >> program and choose scenario #7 to simulate and view a realistic flight in order to analyze the performance of the drone model. To do this, the user needs to follow the steps below:

    a. The first screen display is as follow: 

       Sélectionner le scénario de vol :
       1 - Vol normal
       2 - Vol dégradé - moteur défaillant
       3 - Vol dégradé - perte du signal GNSS
       4 - Vol dégradé - perte de communication GCS
       5 - Vol partiellement annulé - retour à la base
       6 - Vol entièrement annulé - atterrissage d'urgence
       7 - Choix IATA, chemin et anomalies

       Enter the number << 7 >> and press the ENTER key on the computer's keyboard.


    b. Choose the values of vertical and horizontal speeds during the takeoff phase.

       At this stage, the user must enter a value between 0.2 and 40 for vertical speed (m/sec) and a value between 40 and 80 for horizontal speed (m/sec) at takeoff, with a comma between the two speed values. 
       Example: for a vertical speed of 18.5 m/sec and a horizontal speed of 55.8 m/sec, enter 18.5,55.8 .


    c. Choose the value of the cruise altitude and speed in normal flight state.

       The user must enter a value between 200 and 6000 for cruise altitude (m) and a value between 80 and 150 for cruise speed (m/sec) during flight. 
       Example: for a cruise altitude of 5000 m and a cruise speed of 120 m/sec, you must enter 5000,120 .


    d. Choose the values of vertical and horizontal speeds during the approach and landing phase.

       The user must enter a value between 0.2 and 40 for vertical speed (m/sec) and a value between 30 and 60 for horizontal speed (m/sec) for landing phase, with a comma between the two speed values. 
       Example: for a vertical speed of 14.5 m/sec and a horizontal speed of 47.0 m/sec, enter 14.5,47 .


    e. Then, the list of IATA (three-character code) or ICAO (four-character code) waypoints and airports available in database will be displayed.

       The user must manually enter the IATA code for the departure airport or location. 

       If a message appears saying that several locations have the same IATA code, then it will list the names of these localities. In this case, the user must manually enter the ID number assigned to the specific location that they want, once in the sub-list of locations displays. 


     f. Then, the user will be asked to enter the target arrival location.

       The user must manually enter the IATA code of the arrival airport or location. 


     g. Then the program will automatically calculate, number and display all waypoints of the initial flight plan between the departure  and arrival points. 

        It will then ask the user to choose the waypoints which are in no-fly zones and are to be avoided (waypoints forbidden to overfly  for any reasons) if applicable. 
        Example: if waypoints #2 and #4 of the initial flight plan are to be avoided, then the user must enter 2,4 . 


     h. If none of the waypoints in the initial flight plan are within no-fly zones, the user must enter 0 : << Arrival point number >> 
        Example: for an initial flight plan with a total of 15 waypoints, with no forbidden waypoints, enter 0:15 .

        If the user enters a number of waypoints to be avoided in the initial flight plan, then the program will ask them to choose the type of circumvention (one choice out of three) to be used to fly around each waypoint reported prohibited:

        1 - altitude seule (circumvention by altitude only)
        2 - latitude et longitude (circumvention by latitude and longitude only)
        3 - altitude et latitude/longitude (circumvention by altitude, latitude and longitude)

        The user must enter the circumvention type (1, 2 or 3) for each waypoint to be avoided. 


     i. If the user chooses option #2 (circumvention in latitude and longitude), the program will automatically look for the alternative waypoint(s) to use to fly around the forbidden waypoint. If there are no alternative waypoints (in the database) to use at a reasonable distance to fly around the no-fly waypoint, the program will display a message saying that this waypoint is impossible to fly around without violating one or more no-fly zones.

        If the user chooses option #1 (altitude bypass only) or #3 (altitude, latitude and longitude bypass), the program will ask them to enter, for each forbidden waypoint, the value to be added to or to be deducted from the cruising altitude in order to carry out this circumvention by altitude.

        The user must enter a value between -500 to 500m for the altitude circumvention over or under each waypoint they previously reported as a no-fly one.


     j. Next, the program will inform the user that, for each leg of the final flight plan defined, they can simulate up to 3 incidents simultaneously (internal drone failure or environmental anomalies). The incident choice(s) are presented as follow: 

        0 ou N/A  = Non applicable, aucune anomalie
        2         = Panne moteur          (scénario 2)
        3         = Perte GNSS            (scénario 3)
        4         = Perte COM / CCS       (scénario 4)
        5         = Retour à la base      (scénario 5)
        6         = Atterrissage d'urgence (scénario 6)

        The above display means that if the user does not want to simulate any incident on the active flight leg, they must enter 0 or N/A for this leg.
        If the user wants to simulate one or more incidents on the active leg, they have two possible ways of choosing the incident(s) they want to simulate on this leg:

        - Option #1 (the longest option) : 
                   0 ou N/A  = Non applicable, aucune anomalie
                   2         = Panne moteur          (scénario 2)
                   3         = Perte GNSS            (scénario 3)
                   4         = Perte COM / CCS       (scénario 4)
                   5         = Retour à la base      (scénario 5)
                   6         = Atterrissage d'urgence (scénario 6)

                   First, choose the number of incidents to simulate on the active leg. 
                   Then enter the identification number of each incident chosen from the list above (enter one incident at a time).
                   Example: - Number of incidents: 2 (two incidents in total to be simulated simultaneously on this leg).
                            - First incident: 4 (simulate a loss of communication with the GCS).
                            - Second incident: 3 (simulate a GNSS signal loss).

        - Option 2 (fastest option to simulate the same incidents on the same section):

                   0 ou N/A  = Non applicable, aucune anomalie
                   2         = Panne moteur          (scénario 2)
                   3         = Perte GNSS            (scénario 3)
                   4         = Perte COM / CCS       (scénario 4)
                   5         = Retour à la base      (scénario 5)
                   6         = Atterrissage d'urgence (scénario 6)

                   Examples: 

                   - To simulate simultaneously two incidents in total on a leg, the first incident being the loss of communication with the GCS (incident #4) and the second one being the loss of the GNSS signal (incident #3), the user can enter directly: 4,3 without specifying beforehand that he wants to simulate a total of 2 incidents on this section.

                   - To simulate simultaneously three incidents in total on a same leg, the first being the loss of one of the drone's two engines (incident #2), the second one being the loss of communication with the GCS (incident #4) and the third being the loss of the GNSS signal (incident #3), the user can directly enter: 2,4,3 .


===========================================================================


Expected results: 

- Display of all messages and data transmitted between the internal modules of the system on the one hand, and between the drone and the Ground Control Center (CCS) on the other.
- The 2D graph of the simulated trajectory, seen from the XY plane, will be displayed.
- The 2D graph of the simulated trajectory, seen from the YZ plane, will be displayed.
- The 2D graph of the simulated trajectory, seen from the XZ plane, will be displayed.
- The 3D graph of the simulated trajectory, seen from XYZ space, will be displayed.

