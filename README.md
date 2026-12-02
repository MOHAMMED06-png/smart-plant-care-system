# smart-plant-care-system

Smart Plant Management System

A C++ project that demonstrates the core concepts of Object-Oriented Programming (OOP) by simulating a smart garden. The system monitors each plant's soil moisture and temperature, then automatically decides when to water it and how to care for it.

💡 Project Idea

The garden contains several plants of different types (a rose, a tomato, and a cactus). Each plant has a sensor that measures moisture and temperature, and the smart system checks every plant and reacts to the readings:

If moisture is below 40% → the plant is watered automatically with the amount suited to its type.
If temperature is above 35°C → the plant's health decreases.
Then each plant performs its own daily care routine.
🧱 Class Structure
Class	Responsibility
Sensor	Stores moisture and temperature readings
Plant	Abstract base class with everything plants have in common
Flower	Inherits from Plant, adds a color
Vegetable	Inherits from Plant, adds a days-to-harvest counter
Cactus	Inherits from Plant, needs very little water
SmartGarden	Manages all plants and runs the smart system
            Plant  (abstract)
              │   has-a Sensor
     ┌────────┼─────────┐
   Flower  Vegetable  Cactus

SmartGarden ── holds ──► vector<Plant*>
📚 OOP Concepts Used and Why
1. Classes & Objects

What we used: Every element of the garden (sensor, plant, garden) has its own class, and each actual plant is an object created from its class.
Why: To organize the code so each object has its own data and behavior, mirroring the real world (a plant has a name, health, and gets watered).

2. Encapsulation

What we used: The moisture and temperature variables in Sensor are private and can only be changed through setMoisture() and setTemperature().

cpp
void setMoisture(int m) { moisture = (m < 0) ? 0 : (m > 100 ? 100 : m); }

Why: To protect data from invalid values. Any moisture reading outside 0–100 is automatically corrected.

3. Access Modifiers
Modifier	Where used	Why
private	id in Plant, data in Sensor	Hide sensitive data from everyone, even child classes
protected	name, health, sensor in Plant	Accessible to child classes only
public	Functions like water() and smartCheck()	The interface used from outside the class
4. Constructor

What we used: Plant(string n, int w) sets the plant's name, water need, and initial health, and generates an automatic ID using a static counter.
Why: To guarantee every object starts in a valid, ready-to-use state and to avoid forgetting to initialize data.

5. Destructor

What we used: virtual ~Plant() prints a message when a plant is removed, and SmartGarden triggers it using delete.
Why: To clean up memory when objects are no longer needed. It is virtual so the real object (rose or cactus) is destroyed correctly when deleted through a Plant* pointer.

6. Inheritance

What we used:

cpp
class Flower : public Plant { ... };

Why: To avoid code duplication. Name, health, sensor, and watering functions are written once in Plant, and each new type inherits them and adds only what is specific to it.

7. Polymorphism

What we used: virtual functions such as displayInfo() and dailyCare(). The garden stores plants in a vector<Plant*> and calls the same function on all of them:

cpp
for (Plant* p : plants) p->smartCheck();

We also made dailyCare() a pure virtual function (= 0), so Plant itself cannot be instantiated and every plant type must implement its own care routine. Why: To treat all plants the same way while each type behaves differently (the rose needs sunlight, the cactus needs little water). Adding a new plant type requires no changes to the garden code.

8. Function Overloading

What we used: Three versions of water:

cpp
water();                    // default amount for the plant
water(100);                 // a specific amount
water(150, "Rain water");   // amount and water type

Why: To keep one name for the operation (watering) while allowing flexible ways to call it. The compiler picks the right version based on the arguments.

9. Composition

What we used: The Plant class contains a Sensor object.
Why: A plant has a sensor (has-a relationship). Inheritance would be wrong here because a sensor is not a kind of plant.

⚙️ How the Program Works
Create a SmartGarden object and add the rose, tomato, and cactus.
Simulate sensor readings (moisture and temperature for each plant).
Display all plants' information with showAll().
Run runSmartSystem(), which calls smartCheck() on each plant:
Check moisture and water automatically if the soil is dry.
Check temperature and reduce health if it is too hot.
Perform the daily care specific to the plant type.
Demonstrate function overloading with three watering methods.
When the program ends, all plants are deleted and each destructor runs.
Sample Output
Checking Tomato...
  Moisture is OK
  Too hot! Health decreased
  Vegetable: fertilizing, harvest in 29 days
Checking Aloe Cactus...
  Soil is dry -> auto watering
  Aloe Cactus watered: 50 ml
  Cactus: very little water

--- Overloading demo ---
  Rose watered: 200 ml
  Rose watered: 100 ml
  Rose watered: 150 ml
  (type: Rain water)

