# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:23.11.2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
STEP 1: Identifying the given model
Study the given drawing (Fig. 1, shown under INPUT) carefully before opening the software. The model is a
wooden chair shown in front, side and isometric views. Break it down into separate parts, because in a bottom-up
approach each part is designed first and the parts are assembled afterwards. Note the key dimensions (all in the
units of the drawing):
• Legs: four legs, each 40 high, placed 35 apart in the front view (the rear legs continue upward as the
backrest posts).
• Seat: a flat slab 6 thick, with a span of 43 in the side view.
• Backrest: two posts rising 56 above the seat and leaning backward, with rounded top corners (R2 and R3).
The overall depth of the chair is 64.
• Rails: two horizontal cross-rails, each 4 thick, positioned at 20 and 16 spacing above the seat, with 12 left at
the top.
Decide which part will act as the base (here, the base/seat frame that carries the slots) and which parts will be
fitted into it. Also decide the unit system (for example millimetre) before starting, and list the parts to be modelled:
Leg, Seat, Backrest post and Cross rail.
STEP 2: Designing the individual parts
Open Autodesk Fusion 360 and create a separate design file for every part, so that each one can be modelled,
edited and saved independently:
• Go to File > New Design and save it with a clear name (for example Leg, Seat, Backrest, Rail) using File >
Save.
• Select Create Sketch, choose a plane (the X-Y plane is used for the cross-section) and draw the profile with
the Rectangle tool. Fix its size with the Sketch Dimension tool so that the sketch becomes fully
constrained.
• Click Finish Sketch, then use Extrude (shortcut E) to give the profile its height or thickness.
• Leg: sketch the square cross-section of the leg and extrude it to a height of 40.
• Seat: sketch the seat outline for the given span and extrude it to a thickness of 6.
• Backrest post: extrude the post to a length of 56 and tilt it backward as in the side view; round the two top
corners with the Fillet command using R2 and R3.
• Cross rail: sketch the rail between the two posts (35 apart) and extrude it to a thickness of 4.
• Check each part from the ViewCube and the Browser panel, then save every part file before moving on.
STEP 3: Importing the components
Create a new design that will serve as the assembly project and bring in every part that has already been
modeled. The parts used here are the Leg, Seat, Backrest post and Cross rail. To import a part, use the Insert
Derive option (Insert > Insert Derive). In the dialog, browse to the saved part file, select the bodies/components
you need and click OK. Because Derive keeps a link to the source file, any later change to a part updates
automatically in the assembly. Repeat this for every part (the legs and rails are derived more than once or copied
after the first import). In Fusion 360, Derive also appears in the Create menu, as shown below


<img width="255" height="160" alt="image" src="https://github.com/user-attachments/assets/9ba5cbf6-ca4e-4a91-981a-843bf3837a32" />

STEP 4: Placing the base on the X-Y plane
Place the base model on the X-Y (horizontal) plane so that it becomes the fixed reference of the assembly. All
other parts are positioned relative to it, so this keeps the assembly stable and correctly oriented. If the base is not
lying flat on the plane, rotate or move it until it is. Right-click the base component in the Browser and choose
Ground so that it cannot move while the other parts are fitted.
STEP 5: Aligning the components
Align the imported Leg model into its slot on the base, using Modify > Align:
• Select the component to be aligned and choose the "From" reference (a face, edge or point on the
component).
• Select the "To" reference, the matching face, edge or point on the slot of the base.
• Check the preview. At first the component may come in the wrong way round; use the Flip option to bring it
to the desired position.
• Click OK to confirm the alignment.
STEP 6: Aligning the remaining components
Repeat the same From/To alignment (and Flip if needed) for each of the other components, so that every part sits
in its respective slot on the base component, until the whole assembly is complete: the four legs under the seat,
the two backrest posts at the rear and the two cross-rails between the posts.
Note: If a component does not fit properly into its slot after aligning, use the Move option to shift it by the required
distance or angle until it sits correctly in the slot. Finally, rotate the model with the ViewCube and check that no
part overlaps or leaves a gap, then save the assembly file.
STEP 7: Converting the assembly into the orthographic view
As stated in the aim, the finished assembly is converted into orthographic views. Click the workspace selector at
the top left (the DESIGN drop-down) and choose Drawing > From Design. Select the assembly, set the sheet
size, scale and standard, and place the base view; the front, side and top views can then be projected from it.
• In the Drawing dialog, choose the sheet size (for example A3 or A4), the scale and the drawing standard
(ISO or ASME).
• Place the Base View (Front) and move the cursor to project the Side and Top views from it; add an
Isometric view if required.
• Use the Dimension tool to add the leg height, seat thickness, overall width and the R2 and R3 radii



<img width="321" height="382" alt="image" src="https://github.com/user-attachments/assets/ca30352e-92f9-4bbd-8862-8504d7fe465a" />



![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:

<img width="1152" height="782" alt="Screenshot 2026-12-18 085037" src="https://github.com/user-attachments/assets/e58e2afe-96a9-4974-a57f-4e94bff701d6" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
