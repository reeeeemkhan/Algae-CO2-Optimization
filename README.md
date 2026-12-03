# Carbon Dioxide Reduction Through an Optimized, Closed-Loop Algae Photobioreactor System: Design and Evaluation

ESP32-based --> Embedded Systems --> FeedBack Control

## 1. Introduction & Background - Climate Problem and Potential Solution

  The growing carbon-dioxide levels in the atmosphere are beginning to catalyze irreversible ramifications on the environment and public health. The change in Earth's climate is primarily due to greenhouse gases (GHGs) in the atmosphere. Carbon dioxide is the largest contributor to human-caused greenhouse gas emissions.

  Over the past decade, atmospheric carbon dioxide concentrations have increased by approximately 2.6 parts per million (ppm) annually. However, NOAA reported an increase of 2.75 ppm of carbon dioxide during 2024, which is the largest one-year increase in its global record. In 2024, the global atmospheric average reached 422.8 ppm, and preliminary estimates place the 2025 average at approximately 425.6 ppm.

  Earth has already experienced substantial warming compared to the pre-industrial era. The World Meteorological Organization estimated that the global average temperature in 2025 was approximately 1.44°C above the 1850-1900 average. If action to mitigate climate change does not offset the greenhouse gases that we continue to produce, the economic, agricultural, environmental, and health related reprecussions will be extremely detrimental to human survival and the planet's overall wellbeing.


  ### Why Algae?
  Algae is a promising biological approach to removing carbon dioxide through photosynthesis. They are among the most efficient photosynthetic organisms on Earth. Algae accounts for over 50% of the world's photosynthesis. Algae comes in many different shapes and sizes, and especially macroalgae is not maintenance. 

  My initial research focused on microalgae, particularly Chlorella vulgaris, because of its potential applications in carbon dioxide capture. However, microalgae cultivation and analysis would have required equipment and biological monitoring capabilities that were not relatively available to me, including microscopy.

  For the physical prototype, I chose Chaetomorpha, which is a marine macroalga commonly known as chaeto. Macroalgae was more accessible and could be observed and handled without specialized microscopy. Chaeto has very rapid carbon intake, and does not have a tendency to become sexual, release spores and crash (such as Caulerpa algae).

  This algae photobioreactor explores whether a closed-loop technological system can work in tandem and enhance an existing biological process rather than attempting to replace it. The reactor uses approximately 3L of saltwater and an initially measured 677g wet mass of chaeto.

  ## Why Implement a Closed-Loop System?
  Many algae cultivation systems operate under fixed environmental conditions, assuming that one set of light, temperature, and airflow settings will consistently produce the best results. However, the conditions that maximize algae's photosynthetic efficiency can change over time as it is a living organism. 

  The purpose of implementing a closed-loop system is to enhance an existing biological process through continuous feedback and optimization. It is to introduce the idea that we have become so evolved in our technology that we could use it to enhance natural photosynthetic systems in order to more effectively advance towards our climate goals. 
  
  Existing algae bioreactors are often designed for aquarium maintenance, where algae removes excess nutrients from water. I used a closed-loop control system to take this idea further and apply it to air purification, instead of relying on fixed operating codnditions.

## 2. Business Case - A Biological Solution for an Urbanized World

  ### The issue with Relying Solely on Trees
  Trees are an extremely important part of reducing carbon dioxide in the atmosphere. However, I do not believe that planting trees alone with be sufficient to address the scale of our climate crisis.
  
  Trees require significant land, time to mature, and long-term maintenance. Meanwhile, modern society increasingly depends on concrete infrastructure (roads, buildings, transportation networks, densely populated cities). Realistically, we cannot expect society to replace enough of that infrastructure with forests to help reverse climate change.

  With everything that we are doing, it is not enough to reverse or cancel out the emissions. According to preliminary assessments, Canada is not on track to reach our 2050 net-zero goal. Additionally, we are 20 years behind schedule on the 2030 target under current policies. Projections estimate that 2040 emissions will be at least 202 million tonnes above the net-zero track. 

  ### Proposed Solution
  Algae bioreactors offer a potential method of incorporating biological carbon dioxide processing into environments where planting trees is impractical. 
  
  Unlike trees, algae does not require soil or a large area of open land. It can be cultivated inside contained systems that may be incorporated into indoor and outdoor structures. Algae also does not take months to grow, so it can be implemented efficiently.
  
  Additionally, bioreactors could fit within buildings, offices, transportation facilities, industrial environments, and other urban infrastructure depending on their design. This is because an algae bioreactor can be placed anywhere as it does not need to be connected to a plot of soil. 

  Another benefit is the bioreactor requires less maintenance because the closed-loop system will constantly monitor and adapt conditions in order to maximize CO2 reduction automatically.

  The primary goal of this algae bioreactor is to develop an additional carbon-management technology that works alongside the infrastructure society already depends on. 

  #### Small-Scale application: Biological Air Purifier

  At a small scale, one possible application is a compact biological air processing device. Standard HEPA filters trap airborne particles like dust and allergens without reducing CO2 in the air, whereas algae bioreactors actively absorb CO2 and can be paired with mechanical filters for broader air cleaning. 

  Room air would be circulated through the optimized bioreactor, which would return treated air into the surrounding environment. 
  **Possible applications include:**
  - Homes
  - Classrooms
  - Offices                          
  - Other occupied indoor spaces

    This is a proposed application. A practical device would not replace appropriate ventilation or conventional filtration. Most current algae-based air purifiers are without an optimized closed-loop system, but they use spirulina to conduct photosynthesis as it consumes CO2 at higher rates per unit area than macroalgae. If I were to adapt my project to an air purifier design, I would use spirulina as well.

    #### Long-Term application: Climate Mitigation

    In the longer term, modular algae bioreactors could be integrated into urban infrastructure.
    
    **What would this look like?**
    Enclosed algae system with an inlet and outlet for air. The current project is connected to a power outlet, but in the long term the design will function using batteries as it's sole power source. This means setup will become very flexible.
    
    **Possible applications include:**
    - Installations in commercial and institutional spaces
    - Biological carbon processing systems integrated into buildings
    - Compact systems in locations with limited planting space
    - Larger facilities designed around concentrated carbon dioxide sources.
   
    The advantage I want to investigate is the ability to control and potentially optimize the biological process within a compact physical footprint. However, carbon dioxide absorption is not automatically permanent carbon removal. Large-scale climate benefits would require efficient energy use, sustainable algae cultivation, and appropriate handling or the long term storage of carbon contained in harvested biomass.

    ## 3. Research Question

    **How does implementing a closed-loop control system that uses sensor feedback affect the efficiency and stability of carbon dioxide removal in an algae-based photobioreactor compared with fixed operating conditions?**

    Objectives:
    1. Identify how light intensity, airflow, and cooling conditions influence the measured CO2 performance of the reactor.
    2. Design a feedback-control system that evaluates the effects of changing these variables
    3. Compare automatic optimization with fixed operating conditions
    4. Investigate whether a biological carbon-processing system can be made more efficient through automated environmental control.
   
       The algae system directly measures CO2 concentrations instead of oxygen production. Oxygen generation is part of the underlying photosynthetic process but its not independently quantified in this protoype.

       ## 4. Hardware & Air System
  The reactor is built around an ESP32 microcontroller, which acts as the brain of the system. It receives information from environmental sensors and sends commands to actuators that change the reactor's operating conditions.

  ### Main Components

  **Component -->**                       **Purpose**
  - ESP32 microcontroller  -->             Processes measurements and executes the control algorithm
  - 2 MH-Z19C CO2 sensors   -->            Measure incoming and outgoing CO2
  - DS18B20 waterproof sensor   -->        Measures water temperature
  - BH1750 light sensor     -->            Measures light intensity
  - LED grow lights     -->                Provide adjustable illumination
  - 2 4xAA battery holder-->        Provide energy for fan + servo
  - MOSFET modules            -->          Electronically control LED brightness and cooling
  - Servo motor + air valve    -->         Adjust rate of airflow
  - Air pump + airstone       -->          Deliver air and promote gas exchange
  - Saltwater reactor       -->            Contains algae

### Air circulation & Gas exchange

The reactor uses an inlet and outlet air system for testing.

1. An incoming CO2 sensor measures the concentration of CO2 in the air supplied to the reactor
2. An air pump delivers air through tubing and a servo-controlled valve
3. An airstone turns the incoming air into smaller bubbles, which promote gas exchange with water
4. The gas passes through the reactor and collects in the headspace above the saltwater
5. Outgoing gas passes through a separate CO2 measurement chamber before being released
6. The system compares incoming and outgoing CO2 concentrations to evaluate reactor performance

   The bubbles do not produce oxygen, oxygen is generated by the algae through photosynthesis.

## 5. The Closed-Loop control system

The central component of my project that sets it apart from current available algae bioreactors is a closed-loop system that measures algae performance and automatically adjusts its environment to improve CO2 removal. 

The system uses three environmental controls, coordinated by a CO2 performance evaluator.

### System 1 --> Temperature

**Input:** DS18B20 waterproof temperature sensor
**Actuator:** Cooling fan

The program uses temperature hysteresis to prevent constant switching:
- At 28°C or higher, the fan is forced ON
- At 27°C or lower, the thermal override is released
- Ensures that the optimizer can test fan ON/OFF performance under safe conditions

  This provides temperature protection while allowing cooling to be optimized. Reliable protection depends on a functioning temperature sensor, which has intermittenly disconnected during testing.

  ### System 2 --> Light Intensity

  **Input:** BH1750 light sensor and CO2 measurements
  **Actuator:** Dimmable LED grow lights

  LED brightness is controlled using pulse-width modulation (PWM), which rapidly switches power ON and OFF to regulate brightness.
  **The optimizer tests these settings:**

  |Setting | PWM |
  |:---|---:|
  |LOW | 30|
  |MEDIUM | 90|
  |HIGH| 128|

  The light sensor monitors illumination, while the CO2 measurements determine which brightness setting performs best. The program does not maintain a fixed lux target.

  ### System 3 --> Airflow

  **Input:** CO2 sensors
  **Actuator:** Air pump with servo-controlled valve

  The optimizer tests three airflow settings which were calibrated approximately using water displacement:

  |Setting | Servo Angle | Airflow| 
  |:---|---:|---:|
  |HIGH | 0° | 0.223 L/min|
  |MEDIUM | 90°| 0.144 L/min|
  |LOW| 180°| 0.105 L/min|

  The system compares flow-adjusted CO2 performance which accounts for both the concentration difference and the volume of air passing through the reactor. The airflow measurements are preliminary.

  ## 7. CO2 Performance Evaluator and Optimization Algorithm

    The CO2 system acts as the performance evaluator for all three environmental controls.
  **The fundamental measurement is:**
  **CO2 Difference = CO2 IN - CO2 OUT**
  A positive difference means the outgoing air contains less CO2 than the incoming air.

  **For airflow optimization**
  **Performance Score = Airflow Rate x (CO2 IN - CO2 OUT)**
  This estimates relative CO2 processing performance but does not independently prove biological update without reliable sensor calibration and background measurements.

  ### How the Algorithm Works

  1. Start at the baseline settings for light, airflow, and cooling
  2. Compute a CO2 performance score over time using multiple readings and averages
  3. Change ONE target at a time while keeping the other variables consistent
  4. Evaluate whether the target change improved the CO2 performance score after allowing the reactor to stabilize
  5. If performance improves sufficiently, keep the setting and test another. Otherwise, revert and try a different option.
  6. Track previous scores and repeat, allowing the reactor to adapt to changing conditions.

 The code uses rolling averages, improvement margins, and temperature hysteresis to limit unnecessary adjustments.

 ### Optimization Sequence

 |Stage | Duration |
  |:---|---:|
  |Light: LOW, MEDIUM, HIGH |~15 minutes|
  |Airflow: HIGH, MEDIUM, LOW |~15 minutes|
  |Fan: ON vs OFF| Up to 120 minutes|
  |Monitoring pause| 1 minute|

  The sequence repeats automatically. Fan testing is conditional on safe temperatures.

  ### Operating Modes

  Control Mode: Fixed light and airflow settings with temperature monitoring and fan control

  Optimization Mode: Automatically tests and compares operating conditions, retaining settings that meet the programmed improvement criteria. 
  
  - This allows the reactor's closed-loop feedback system be compared with fixed and open-loop operation.

  ## 6. Implementation & Results 

  The project was programmed in C++ using Arduino IDE. 

  The repository includes:
  - testSketch.ino --> initial reactor prototype and sensor integration
  - finalOptimizationSketch.ino --> integrated light, airflow, and cooling optimization system

    The experimental data and 30 minute CO2 averages are documented separately.
    [View Experimental Results] (results/README.md)





 
  

  
  

  

  
  

  
    

    

    

 
  
  

  

  

  
