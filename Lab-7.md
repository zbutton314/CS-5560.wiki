# Description
ICP-7 covered the process of creating logically sound ontologies using Protege.

# Objective
The objective was to create our own ontology in Protege, including classes, object/data properties, and individual instances.

# Design/Implementation
I decided to partially create an ontology related to car ownership.

**Entities**
- Me (Class = Person/Owner, PersonName = "Zach Button")
- MyCar1 (Class = Automobile/Car/Convertible, ModelName = "S2000")
- MyCar2 (Class = Automobile/Car/Sedan, ModelName = "Cadenza")
- MyCar3 (Class = Automobile/Truck/SportUtilityVehicle, ModelName = "FJ Cruiser")
- F20C (Class = Motor/4CylinderMotor/I4, RatedHorsepower = 240)
- LambdaII (Class = Motor/6CylinderMotor/V6, RatedHorsepower = 293)
- 1GRFE (Class = Motor/6CylinderMotor/V6, RatedHorsepower = 260)
- Honda (Class = Manufacturer)
- Kia (Class = Manufacturer)
- Toyota (Class = Manufacturer)

**Predicates**
- hasMotor (Domain = Automobile, Range = Motor)
- isManufacturedBy (Domain = Automobile, Range = Manufacturer)
- isOwnedBy (Domain = Automobile, Range = Owner)

**Triplets**
- (MyCar1, hasMotor, F20C)
- (MyCar1, isManufacturedBy, Honda)
- (MyCar1, isOwnedBy, Me)
- (MyCar2, hasMotor, LambdaII)
- (MyCar2, isManufacturedBy, Kia)
- (MyCar2, isOwnedBy, Me)
- (MyCar3, hasMotor, 1GRFE)
- (MyCar3, isManufacturedBy, Toyota)
- (MyCar3, isOwnedBy, Me)


# Screenshots (VOWL Graph)
- Top: https://github.com/zbutton314/CS-5560/blob/main/Lab7/Explanations/Lab7_VOWL_Top.png
- Left: https://github.com/zbutton314/CS-5560/blob/main/Lab7/Explanations/Lab7_VOWL_Left.png
- Right: https://github.com/zbutton314/CS-5560/blob/main/Lab7/Explanations/Lab7_VOWL_Right.png
- Bottom: https://github.com/zbutton314/CS-5560/blob/main/Lab7/Explanations/Lab7_VOWL_Bottom.png

# Video
https://github.com/zbutton314/CS-5560/blob/main/Lab7/Explanations/icp7_video.mp4

# Conclusion
### What have you learned?
I learned a lot with this week's lab. All the concepts described above were new to me, and Protege was an entirely new tool.  However, it didn't take long with the tutorial to feel comfortable in the toolset and the process of developing an ontology. 

### What challenges did you face?
I had some misunderstandings that didn't appear until Protege's Reasoner found logical inconsistencies, and these required some restructuring of my ontology. For example, my intention was for an Automobile to consistOf multiple classes, like Motor, Tire, and Seat. However, I also marked those three classes as disjoint, (ex. because a motor cannot be a seat in this context). However, this implied that an instance of Motor was also an instance of Tire (because of the "intersection" logic of Ranges), which conflicted with the disjoint condition. I learned that those various components would need to be connected to Automobile via specific Object Properties, like hasMotor, hasTire, and hasSeat.