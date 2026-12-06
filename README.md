<img width="633" height="333" alt="image" src="https://github.com/user-attachments/assets/54d92354-2892-4049-900f-bd2c4cbf4f60" /># EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 


### PROCEDURE:

### Part 1: Base Plate Design

1. Open Autodesk Fusion 360 and select New Design.

<img width="746" height="462" alt="image" src="https://github.com/user-attachments/assets/ab344cf4-13b8-4c93-a144-fdae6bed2313" />


3. Click Create Sketch and select the XY plane.

<img width="493" height="412" alt="image" src="https://github.com/user-attachments/assets/fde291bd-e9d5-4d21-8405-dd11a1be82c9" />

4. Use the Line tool to draw the outer shape of the base plate according to the given dimensions.


5. Apply the required dimensions using the Sketch Dimension (D) tool.

<img width="587" height="585" alt="image" src="https://github.com/user-attachments/assets/c7b31b1c-b81d-408d-b824-0a8f68963c7e" />

6. Use the Circle tool to create the required holes at their respective positions.

<img width="527" height="445" alt="Screenshot 2026-11-16 100254" src="https://github.com/user-attachments/assets/7553dac3-f407-4d81-a3aa-09638e6f28f2" />

7. Draw the large circular opening in the middle of the base plate.


9. Click Finish Sketch
10. Select the closed profile and use Extrude (E) to give a thickness of 3 mm.

<img width="437" height="408" alt="Screenshot 2026-11-16 110424" src="https://github.com/user-attachments/assets/7108e0ac-64f6-4870-952b-e716e4cb1d9b" />

11. Use the Cut operation to remove the circular holes and unwanted portions.
12. 
13. Rename the component as Base Plate.





### Part 2: Spur Gear Design



1. Create a new component and select Create Sketch on the XY plane.
2. 
3. Open the Utilities menu and select the Spur Gear generator, if available in your Fusion 360 version.

<img width="716" height="293" alt="image" src="https://github.com/user-attachments/assets/3effd281-10d8-4f89-a5ad-1b77443c9a34" />

3. Enter the following gear parameters:
- Module = 1.125
- Number of teeth = 24
- Pressure angle = 20°
- Gear thickness = 3 mm
- Hole diameter = 3 mm
- Root fillet radius = 0.1 mm

<img width="250" height="577" alt="Screenshot 2026-12-06 124123" src="https://github.com/user-attachments/assets/f3a0cb8f-b0f5-487a-98b3-1d0751a3e165" />

4. Click OK to generate the gear profile.


5. Select the gear profile and extrude it to 3 mm.


6. Create the required centre hole using the Hole or Extrude Cut command.

  <img width="501" height="327" alt="Screenshot 2026-12-06 124202" src="https://github.com/user-attachments/assets/c99a9765-d046-442a-8b0a-f838b13814b8" />

7. Repeat the same procedure to create the second gear.

<img width="730" height="702" alt="image" src="https://github.com/user-attachments/assets/7cae54a6-7244-4532-8409-0dd96942849a" />

8. Rename the components as Gear
9. 
 <img width="557" height="371" alt="image" src="https://github.com/user-attachments/assets/556aa2e5-e4f7-4786-a84c-49253ebd74be" />

### Part 3: Connecting Link Design









1. Create a new component and select the XY plane.

 2.<img width="426" height="321" alt="Screenshot 2026-11-20 173157" src="https://github.com/user-attachments/assets/532fa1b3-064e-4088-b92d-c915030ea174" />

3. Click Create Sketch.
4. Draw two circles with the required hole diameters.

5. <img width="527" height="445" alt="Screenshot 2026-11-16 100254" src="https://github.com/user-attachments/assets/0ec0f386-e90a-45d3-881d-3f1bfc9df2d8" />

6. Keep the distance between the two hole centres as 31 mm.
7. Connect the circles using straight lines and arcs to form the connecting link.

<img width="745" height="512" alt="Screenshot 2026-11-16 091119" src="https://github.com/user-attachments/assets/cbb94514-e73a-4156-add5-3285415b9bfd" />

8. Apply the required dimensions using the Sketch Dimension tool.
9. Click Finish Sketch.
10. Select the profile and extrude it to 3 mm.

<img width="581" height="345" alt="image" src="https://github.com/user-attachments/assets/85c1e32a-260f-4d28-ad29-b67ffd2d21a9" />

11. Repeat the procedure to create the remaining connecting links.

<img width="297" height="240" alt="Screenshot 2026-12-06 124803" src="https://github.com/user-attachments/assets/1c864ed9-fa90-41e2-be4d-7b6af10cb68b" />




### Part 4: Clamp Design









1. Create a new component and select the XY plane.
2. Start a new sketch.

3. <img width="402" height="333" alt="Screenshot 2026-11-16 100237" src="https://github.com/user-attachments/assets/c1ed8755-bd11-4381-8b2b-75c80c38001b" />

4. Draw the circular ends using the Circle tool.
5. Maintain a distance of 22 mm between the two hole centres.
6. Draw the extended arm using the Line and Arc tools.
7. Apply the given dimensions and angle of 157.65°.
8. Create the required holes with the specified diameters.

9. <img width="662" height="385" alt="image" src="https://github.com/user-attachments/assets/21b1b8fb-67cd-4d08-ae75-f4f65dcbbc2d" />

10. Click Finish Sketch.
11. Extrude the profile to a thickness of 3 mm.
12. Rename the component as Clamp.
13. Now copy and paste it.

    <img width="500" height="460" alt="image" src="https://github.com/user-attachments/assets/163fff75-f072-4ac4-a20a-e76778e842ee" />




### Part 5: Assembly of Robotic Gripper
1. Open a new design and insert the base plate.


2. Fix the base plate using the Ground option.


3. Insert the two spur gears onto the base plate.


4. Position the gears so that their teeth mesh correctly.


5. Use  Joint to connect the gears to the base plate.

6. 
<img width="740" height="735" alt="Screenshot 2026-11-17 125005" src="https://github.com/user-attachments/assets/e8604952-c682-4bff-ad81-67461c658c98" />


7. Insert the connecting links and place them at the required positions.
8. Attach the links to the gear and other pivot points using Revolute Joints.


9. Insert the clamp components at the front ends of the connecting links.

10. <img width="633" height="333" alt="image" src="https://github.com/user-attachments/assets/bec7e7f0-5792-4adc-ac96-fab8da1d494e" />

11. Connect the clamp components using the appropriate joints.
12. Adjust the positions of all components to match the given assembly drawing.
13. Check the movement of the gears and links using Drive Joint.

14. <img width="740" height="522" alt="Screenshot 2026-12-06 134617" src="https://github.com/user-attachments/assets/e0217b14-6f18-44ce-a708-74efae951222" />

15. Save the completed design.

16. create a drawing.

17. <img width="431" height="428" alt="Screenshot 2026-11-24 203747" src="https://github.com/user-attachments/assets/7a34f29f-d3b5-4440-8467-381714850ac8" />

## OUTPUT:

<img width="912" height="567" alt="Screenshot 2026-12-06 132609" src="https://github.com/user-attachments/assets/e1e87133-49e5-4191-8a3e-ac60c37b011b" />

<img width="998" height="696" alt="Screenshot 2026-12-06 133809" src="https://github.com/user-attachments/assets/3c67e8a2-80d1-4193-a192-bbf5c9ce1081" />


## RESULT:
This has been created using Autodesk Fusion 360 tool.
