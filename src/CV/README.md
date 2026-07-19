# Computer Vision

## 1. Learning Objectives

After studying this chapter, you should be able to:

1. Define **machine vision** and explain its purpose.
2. Identify the major components of a machine-vision system.
3. Describe every step in the machine-vision pipeline.
4. Differentiate machine vision, computer vision, and image processing.
5. Explain the role of illumination, cameras, preprocessing, segmentation, feature extraction, and classification.
6. Discuss major applications of machine vision with suitable examples.
7. State the advantages, limitations, and challenges of machine-vision systems.
8. Write structured answers for short-, medium-, and long-answer exam questions.

---

# 2. Concept of Machine Vision

## 2.1 Meaning

**Machine vision** is the technology that enables a machine or computer system to acquire images of the real world, process and analyze those images, and make decisions or perform actions based on the extracted visual information.

In simple terms:

> Machine vision gives a machine the ability to “see,” interpret what it sees, and respond automatically.

A human inspector may look at a product, identify a defect, and remove the defective product from a production line. A machine-vision system performs the same general task using a camera, illumination, computer hardware, image-processing algorithms, and an output mechanism.

## 2.2 Exam-Ready Definition

> **Machine vision is an automated technology in which images are captured by sensors, processed by a computer, and interpreted to inspect objects, guide machines, measure features, identify patterns, or control a process.**

## 2.3 Basic Idea

A machine-vision system performs three broad functions:

1. **See:** Capture an image of an object or scene.
2. **Understand:** Process the image and extract useful information.
3. **Act:** Produce a decision, report, alarm, or control signal.

This can be summarized as:

\\[ \text{Physical scene} \rightarrow \text{Image} \rightarrow \text{Information} \rightarrow \text{Decision or action} \\]

## 2.4 Example

Consider a factory that produces glass bottles. A machine-vision system can:

1. illuminate each bottle;
2. capture its image using a camera;
3. remove noise and improve contrast;
4. locate the bottle and its cap;
5. measure the fill level;
6. detect cracks, missing caps, or incorrect labels;
7. classify the bottle as **acceptable** or **defective**; and
8. send a signal to a robotic arm to remove the defective bottle.

This example demonstrates that machine vision is not limited to capturing pictures. It converts visual input into an automated decision.

---

# 3. Why Machine Vision Is Needed

Humans are good at understanding complex visual scenes, but human inspection can become slow, tiring, inconsistent, or unsafe. Machine vision is useful when a task requires:

- high-speed inspection;
- continuous operation;
- repeated and consistent measurements;
- detection of very small defects;
- operation in dangerous environments;
- inspection of a large number of products;
- accurate positioning of robots;
- permanent storage of inspection results; or
- objective decisions based on defined standards.

For example, manually checking thousands of electronic components every hour is difficult. A properly designed machine-vision system can inspect every component at production speed.

---

# 4. Characteristics of Machine Vision

Important characteristics include:

- **Automatic:** It operates with little or no human intervention.
- **Non-contact:** Objects can be inspected without touching them.
- **Fast:** Images can be analyzed in milliseconds.
- **Consistent:** The same inspection rules are applied to every object.
- **Measurable:** It can calculate dimensions, position, angle, color, area, and other properties.
- **Programmable:** Algorithms and acceptance rules can be changed.
- **Integrated:** It can communicate with robots, conveyor belts, programmable logic controllers, alarms, and databases.
- **Data-driven:** Images and results can be stored for traceability and analysis.

---

# 5. Machine Vision, Computer Vision, and Image Processing

These terms are related but are not exactly the same.

| Basis | Image Processing | Computer Vision | Machine Vision |
|---|---|---|---|
| Main purpose | Improve or transform an image | Understand visual information using computers | Use visual information to automate an inspection or control task |
| Typical input | Digital image | Image or video | Image or video from an industrial or operational environment |
| Typical output | Enhanced or modified image | Description, prediction, or interpretation | Decision, measurement, control signal, or physical action |
| Scope | Usually a processing stage | Broad research and application field | Complete practical system involving hardware, software, and control |
| Example | Removing noise from an X-ray image | Recognizing a pedestrian | Detecting a faulty product and activating a rejection mechanism |

### Key Relationship

- **Image processing** provides techniques such as filtering, enhancement, and edge detection.
- **Computer vision** attempts to extract meaning from images.
- **Machine vision** applies these techniques in a complete automated system, often for inspection, measurement, identification, and machine control.

> **Exam tip:** Do not define machine vision as only image processing. Image processing is one part of the complete machine-vision pipeline.

---

# 6. Human Vision and Machine Vision

| Human Vision | Machine Vision |
|---|---|
| Uses the eyes as sensors | Uses cameras and other imaging sensors |
| The brain interprets visual information | A processor and algorithms interpret images |
| Adapts naturally to many unfamiliar situations | Usually designed or trained for defined tasks |
| May become tired or distracted | Can operate continuously if maintained properly |
| Judgement can vary between people | Applies programmed criteria consistently |
| Understands context and ambiguity well | May fail when conditions differ from its design or training data |
| Difficult to measure tiny details repeatedly | Can make precise, repeatable measurements |

Machine vision can exceed human ability in speed, repeatability, and certain measurements. However, human vision is generally more flexible and capable of understanding unfamiliar situations.

---

# 7. Components of a Machine-Vision System

A machine-vision system normally contains the following components.

## 7.1 Object or Scene

The **object or scene** is the real-world item to be inspected or understood. Examples include a bottle, circuit board, vehicle, crop leaf, handwritten page, human face, or road.

The object's size, shape, color, surface, movement, and position affect the design of the entire vision system.

## 7.2 Illumination System

Illumination provides controlled light so that the required features become visible to the camera.

Common illumination arrangements include:

- **Front lighting:** Light falls on the front surface of the object; useful for general surface inspection.
- **Backlighting:** The object is placed between the light and camera; produces a silhouette and is useful for measuring shape and dimensions.
- **Ring lighting:** Light surrounds the camera lens; reduces shadows and is useful for close inspection.
- **Diffuse lighting:** Light reaches the object from many directions; helps reduce glare on shiny surfaces.
- **Dark-field lighting:** Light strikes the object at a low angle; scratches and raised edges appear bright.
- **Structured lighting:** A known pattern, line, or grid is projected on the object; useful for three-dimensional measurement.
- **Infrared or ultraviolet lighting:** Reveals information that may not be visible under ordinary light.

Good lighting is essential because many apparent image-processing problems are actually lighting problems.

## 7.3 Lens and Optics

The lens focuses light from the scene onto the camera sensor. Important lens properties include:

- focal length;
- field of view;
- working distance;
- aperture;
- depth of field; and
- optical distortion.

### Field of View

The **field of view** is the area of the scene visible in the image. The selected lens must allow the complete object or required region to appear with sufficient detail.

### Depth of Field

The **depth of field** is the range of distances over which objects remain acceptably focused.

## 7.4 Camera or Image Sensor

The camera converts incoming light into electrical signals and then into a digital image.

Common camera categories include:

- monochrome cameras;
- color cameras;
- area-scan cameras;
- line-scan cameras;
- infrared cameras;
- thermal cameras;
- depth or 3-D cameras; and
- high-speed cameras.

### Area-Scan Camera

An area-scan camera captures a complete two-dimensional image at once. It is suitable for stationary objects or ordinary scenes.

### Line-Scan Camera

A line-scan camera captures one line of pixels at a time. As the object or camera moves, successive lines form a complete image. It is useful for inspecting continuous materials such as paper, cloth, metal sheets, and conveyor-belt products.

## 7.5 Trigger and Object-Presence Sensor

A trigger tells the camera when to capture an image. A photoelectric or proximity sensor may detect when an object reaches the inspection position.

Correct triggering is important when objects move rapidly on a conveyor.

## 7.6 Frame Grabber or Image-Acquisition Interface

A **frame grabber** or acquisition interface receives image data from the camera and transfers it to memory for processing. Some modern digital cameras connect directly to the processor, so a separate frame-grabber card may not always be required.

## 7.7 Processor or Vision Controller

The processor executes image-processing and decision algorithms. It may be:

- a personal computer;
- an industrial computer;
- an embedded processor;
- a smart camera;
- a graphics processing unit;
- a vision processing unit; or
- a dedicated vision controller.

## 7.8 Machine-Vision Software

The software performs operations such as:

- image enhancement;
- segmentation;
- edge and shape detection;
- measurement;
- feature extraction;
- pattern matching;
- optical character recognition;
- object classification;
- defect detection; and
- decision-making.

## 7.9 Communication and Output Interface

The final decision must reach another system. The vision system may communicate with:

- a programmable logic controller (PLC);
- a robot;
- a conveyor controller;
- a rejection mechanism;
- a warning light or alarm;
- a display;
- a database; or
- a quality-management system.

## 7.10 Actuator

An actuator performs the required physical action. Examples include a robotic arm, air jet, motor, gate, or conveyor diverter that removes a defective product.

---

# 8. General Architecture of Machine Vision

```mermaid
flowchart TD
    A[Object or scene] --> B[Controlled illumination]
    B --> C[Camera and image acquisition]
    C --> D[Image preprocessing]
    D --> E[Segmentation]
    E --> F[Feature extraction]
    F --> G[Recognition or classification]
    G --> H[Decision and output]
    H --> I[Robot, actuator, alarm, or database]
```

The exact architecture varies with the application, but the central principle remains the same: capture visual data, transform it into useful information, and use that information to produce an output.

---

# 9. Steps of Machine Vision

Different books may combine or separate some stages. A complete machine-vision process can be explained through the following steps:

1. problem definition and system setup;
2. scene preparation and illumination;
3. image acquisition;
4. digitization and image representation;
5. preprocessing;
6. segmentation;
7. feature extraction and representation;
8. recognition, classification, or interpretation;
9. decision-making;
10. action, display, communication, and storage.

## 9.1 Step 1: Problem Definition and System Setup

Before capturing images, the problem must be clearly defined.

Questions include:

- What object must be inspected?
- What feature or defect must be detected?
- How small is the smallest important detail?
- How fast is the object moving?
- What level of accuracy is required?
- What variations are acceptable?
- What should happen after a defect is detected?

Example requirement:

> Inspect 120 bottles per minute and reject bottles whose fill level is more than 3 mm below the required line.

A clear requirement helps in selecting the camera, lens, lighting, resolution, processor, and algorithm.

## 9.2 Step 2: Scene Preparation and Illumination

The object is positioned and illuminated so that the desired feature has maximum contrast and unwanted variation is minimized.

For example:

- backlighting can show the outline of a component;
- diffuse lighting can reduce reflection from metal;
- dark-field lighting can make scratches visible;
- structured light can help measure depth.

### Importance

If illumination changes randomly, the same object may appear different in different images. This can cause incorrect segmentation and classification.

Therefore:

\\[ \text{Good image quality} \approx \text{controlled lighting} + \text{proper optics} + \text{correct camera settings} \\]

## 9.3 Step 3: Image Acquisition

**Image acquisition** is the process of capturing an image using a camera or sensor and transferring it to the processing system.

It includes:

- focusing the lens;
- selecting exposure time;
- setting sensor gain;
- triggering the camera;
- capturing the scene; and
- transferring image data to memory.

### Resolution

An image consists of picture elements called **pixels**. Resolution is commonly expressed as width × height.

For example:

\\[ 1920 \times 1080 = 2{,}073{,}600 \text{ pixels} \\]

Higher resolution can reveal smaller details but also increases storage and processing requirements.

### Spatial Resolution Estimate

If a 200 mm-wide field of view is represented by 1000 horizontal pixels, then:

\\[ \text{Object-space resolution} = \frac{200\text{ mm}}{1000\text{ pixels}} = 0.2\text{ mm/pixel} \\]

Thus, one pixel represents approximately 0.2 mm of the object.

> In practice, reliable detection of a feature usually requires more than one pixel across that feature.

## 9.4 Step 4: Digitization and Image Representation

The captured signal is represented as a digital image. A grayscale image can be written as:

\\[ f(x,y) \\]

where:

- \\( x \\) and \\( y \\) identify the pixel position; and
- \\( f(x,y) \\) gives the intensity at that position.

For an 8-bit grayscale image:

\\[ f(x,y) \in \{0,1,2,\ldots,255\} \\]

where 0 usually represents black and 255 represents white.

A color image normally contains three channels:

\\[ I(x,y) = [R(x,y), G(x,y), B(x,y)] \\]

where \\( R \\), \\( G \\), and \\( B \\) represent red, green, and blue intensities.

### Sampling and Quantization

- **Sampling** converts the continuous spatial scene into a grid of pixels.
- **Quantization** maps continuous intensity values to a finite set of digital levels.

## 9.5 Step 5: Image Preprocessing

Preprocessing improves image quality and prepares the image for later analysis. It does not normally make the final decision.

Common preprocessing operations include:

### a. Noise Reduction

Noise is unwanted variation in pixel values caused by the sensor, lighting, transmission, or environment.

Common filters include:

- mean filter;
- Gaussian filter; and
- median filter.

A median filter is especially useful for removing salt-and-pepper noise while preserving edges.

### b. Contrast Enhancement

Contrast enhancement makes important objects more distinguishable from the background.

Methods include:

- contrast stretching;
- histogram equalization; and
- brightness adjustment.

### c. Image Sharpening

Sharpening emphasizes edges and fine details.

### d. Geometric Correction

The image may be rotated, resized, aligned, or corrected for lens distortion and perspective.

### e. Color-Space Conversion

An RGB image may be converted to grayscale or to another color representation such as HSV when color-based separation is required.

### f. Morphological Processing

Operations such as erosion, dilation, opening, and closing modify object shapes in binary images.

- **Erosion:** Shrinks foreground regions and removes small bright noise.
- **Dilation:** Expands foreground regions and fills small gaps.
- **Opening:** Erosion followed by dilation; removes small foreground noise.
- **Closing:** Dilation followed by erosion; fills small holes and connects close regions.

## 9.6 Step 6: Segmentation

**Segmentation** divides an image into meaningful regions and separates the object of interest from the background.

Segmentation answers the question:

> Which pixels belong to the object or defect that must be analyzed?

### Common Segmentation Methods

#### a. Thresholding

Pixels are divided according to intensity. For a threshold \\( T \\), a binary image \\( g(x,y) \\) can be defined as:

\\[ g(x,y) =
\begin{cases}
1, & f(x,y) \geq T \\
0, & f(x,y) < T
\end{cases} \\]

Here, 1 may represent the object and 0 the background.

#### b. Edge-Based Segmentation

Edges are detected where image intensity changes sharply. Edge operators include Sobel, Prewitt, and Canny.

#### c. Region-Based Segmentation

Pixels with similar properties are grouped together. Examples include region growing and split-and-merge methods.

#### d. Color-Based Segmentation

Objects are separated using color information.

#### e. Learning-Based Segmentation

Machine-learning or deep-learning models classify pixels or image regions. This is useful for complex scenes where fixed rules are insufficient.

### Why Segmentation Is Critical

Poor segmentation leads to poor measurement and classification. If the system cannot correctly isolate a defect, later stages may analyze the wrong pixels.

## 9.7 Step 7: Feature Extraction and Representation

After segmentation, useful properties called **features** are calculated from the object or region.

Features provide a compact description of the image content.

### Types of Features

#### a. Geometric Features

- area;
- perimeter;
- width and height;
- diameter;
- orientation;
- centroid;
- aspect ratio;
- circularity; and
- number of corners.

The centroid of a binary object containing \\( N \\) pixels can be expressed as:

\\[ \bar{x} = \frac{1}{N}\sum_{i=1}^{N}x_i,
\qquad
\bar{y} = \frac{1}{N}\sum_{i=1}^{N}y_i \\]

One measure of circularity is:

\\[ C = \frac{4\pi A}{P^2} \\]

where \\( A \\) is area and \\( P \\) is perimeter. A value near 1 indicates a shape close to a circle.

#### b. Color Features

- mean color;
- color histogram;
- color distribution; and
- dominant color.

#### c. Texture Features

Texture describes repeated intensity patterns, smoothness, roughness, or surface structure.

#### d. Edge and Shape Features

- edge direction;
- contour;
- straight lines;
- curves; and
- shape descriptors.

#### e. Keypoint or Local Features

Distinctive local points can support object matching even when position or scale changes.

#### f. Learned Features

Deep neural networks can learn useful feature representations directly from training data.

### Feature Vector

Extracted measurements may be combined into a feature vector:

\\[ \mathbf{x} = [x_1, x_2, \ldots, x_n] \\]

For fruit grading, the vector might contain diameter, mean color, circularity, and texture score.

## 9.8 Step 8: Recognition, Classification, or Interpretation

The extracted features are used to determine the identity, category, state, or meaning of the object.

Typical questions include:

- Is the object present?
- What object is it?
- Is it acceptable or defective?
- Which character is printed?
- Which direction is the object facing?
- What is the object's position?

### Common Approaches

- rule-based classification;
- template matching;
- pattern recognition;
- statistical classifiers;
- decision trees;
- support vector machines;
- artificial neural networks; and
- deep-learning models such as convolutional neural networks.

### Rule-Based Example

A circular washer may be accepted if:

\\[ 19.8 \leq D_{outer} \leq 20.2\text{ mm} \\]

and

\\[ 7.9 \leq D_{inner} \leq 8.1\text{ mm} \\]

If either measurement falls outside the permitted range, the washer is classified as defective.

## 9.9 Step 9: Decision-Making

The system applies acceptance criteria or a learned model to produce a final result.

Possible decisions include:

- pass or fail;
- normal or abnormal;
- object class;
- defect type;
- object coordinates;
- confidence score; or
- recommended action.

A classifier may produce a probability such as:

\\[ P(\text{defective}\mid\text{image}) = 0.96 \\]

If the decision threshold is 0.80, the product is marked defective.

## 9.10 Step 10: Action, Communication, Display, and Storage

The final result is delivered to the required destination.

The system may:

- activate a robotic arm;
- stop a machine;
- reject a faulty product;
- guide a robot to coordinates;
- sound an alarm;
- show a message to an operator;
- store the image and result in a database; or
- generate a quality-control report.

Feedback may also be used to adjust the manufacturing process. For example, repeated detection of underfilled bottles may cause the filling machine to be recalibrated.

---

# 10. Condensed Machine-Vision Pipeline

| Stage | Main Question | Typical Operations | Output |
|---|---|---|---|
| Problem definition | What must the system detect or measure? | Define accuracy, speed, defect, and action | Inspection requirement |
| Illumination and setup | How can the feature be made visible? | Select lighting, lens, position, background | Controlled scene |
| Image acquisition | How is the scene captured? | Focus, exposure, trigger, digitization | Digital image |
| Preprocessing | How can image quality be improved? | Denoising, enhancement, correction | Cleaner image |
| Segmentation | Where is the object or defect? | Thresholding, edge or region detection | Object region or mask |
| Feature extraction | What properties describe it? | Shape, color, texture, dimensions | Feature vector |
| Recognition | What is it or what condition is it in? | Matching, rules, classifier, neural network | Label or interpretation |
| Decision | Does it meet the required criteria? | Threshold, pass/fail rule, confidence test | Decision |
| Output/action | What should the system do? | Control, reject, guide, warn, display, save | Physical or digital response |

---

# 11. Worked Example: Automated Fruit Grading

Suppose a fruit-processing company wants to classify apples according to size, color, and surface defects.

## Step-by-Step Operation

1. **Problem definition:** Decide acceptable diameter, color range, and maximum defect area.
2. **Illumination:** Use uniform diffuse lighting to reduce bright reflections from the apple surface.
3. **Acquisition:** Capture color images as apples pass under a camera.
4. **Preprocessing:** Correct brightness and reduce sensor noise.
5. **Segmentation:** Separate each apple from the conveyor background.
6. **Feature extraction:** Calculate diameter, area, circularity, average color, and dark-spot area.
7. **Classification:** Assign grades such as Grade A, Grade B, or Reject.
8. **Decision:** Determine the output lane for each apple.
9. **Action:** Control a mechanical sorter to direct the apple to the correct bin.
10. **Storage:** Record the grade and image for production statistics.

This system provides fast, consistent grading and reduces dependence on subjective manual judgement.

---

# 12. Applications of Machine Vision

Machine vision is used wherever visual information must be analyzed automatically.

## 12.1 Industrial Inspection and Quality Control

This is one of the most common applications.

Machine vision can detect:

- cracks, scratches, dents, and stains;
- missing or incorrectly assembled parts;
- incorrect color or shape;
- damaged packaging;
- wrong fill level;
- broken seals;
- incorrect labels; and
- surface defects.

### Example

In a beverage factory, cameras inspect whether bottles have the correct fill level, cap, label, and printed expiry date. Defective bottles are rejected automatically.

## 12.2 Measurement and Gauging

Machine vision can make non-contact dimensional measurements such as:

- length;
- width;
- diameter;
- distance;
- angle;
- area;
- gap;
- alignment; and
- position.

### Example

A system measures the outer and inner diameter of a metal washer and checks whether both values lie within tolerance.

## 12.3 Robot Guidance

Machine vision determines the location and orientation of objects so that robots can interact with them.

Applications include:

- pick-and-place operations;
- bin picking;
- welding;
- painting;
- assembly;
- sorting; and
- warehouse automation.

### Example

A camera identifies randomly placed components and provides their coordinates and orientation to a robotic arm.

## 12.4 Identification and Recognition

Machine vision can recognize:

- barcodes;
- QR codes;
- printed or handwritten characters;
- serial numbers;
- logos;
- faces;
- fingerprints;
- vehicle number plates; and
- product models.

### Optical Character Recognition

**Optical character recognition (OCR)** converts images of printed or handwritten text into machine-readable text.

### Optical Character Verification

**Optical character verification (OCV)** checks whether expected text is printed correctly. For example, it verifies a batch number on pharmaceutical packaging.

## 12.5 Assembly Verification

A vision system checks whether all required components are present and correctly positioned.

Examples include:

- confirming that screws are installed;
- checking electrical connector orientation;
- confirming medicine count in a blister pack;
- verifying correct wire arrangement; and
- inspecting printed circuit boards.

## 12.6 Sorting and Grading

Objects can be sorted according to:

- size;
- shape;
- color;
- quality;
- ripeness;
- defect level; or
- product category.

Examples include fruit grading, recycling-material sorting, parcel sorting, and mineral classification.

## 12.7 Autonomous Vehicles and Transportation

Machine vision supports:

- lane detection;
- traffic-sign recognition;
- pedestrian detection;
- obstacle detection;
- driver monitoring;
- parking assistance;
- vehicle counting; and
- automatic number-plate recognition.

Because roads are dynamic and unpredictable, transportation applications often use machine vision together with radar, lidar, GPS, and other sensors.

## 12.8 Medical and Healthcare Applications

Machine vision assists in:

- analysis of X-rays, CT scans, MRI scans, and ultrasound images;
- detection of abnormal tissue;
- cell counting;
- examination of blood samples;
- skin-lesion analysis;
- surgical guidance;
- patient monitoring; and
- pharmaceutical packaging inspection.

Medical systems generally support trained professionals; they require high accuracy, validation, privacy protection, and expert supervision.

## 12.9 Agriculture

Agricultural machine vision can be used for:

- crop and weed detection;
- fruit counting;
- disease detection from leaves;
- grading fruits and vegetables;
- monitoring plant growth;
- identifying ripe crops;
- guiding agricultural robots;
- estimating yield; and
- monitoring livestock.

### Example

A camera mounted on a field robot identifies weeds so that herbicide is applied only where necessary.

## 12.10 Security and Surveillance

Applications include:

- face recognition;
- intrusion detection;
- person tracking;
- suspicious-object detection;
- crowd monitoring;
- access control; and
- abnormal-event detection.

These applications must consider privacy, fairness, legal requirements, and the possibility of false identification.

## 12.11 Traffic Monitoring and Smart Cities

Machine vision is used to:

- count vehicles;
- classify vehicle types;
- estimate traffic density;
- detect traffic violations;
- recognize number plates;
- monitor parking spaces; and
- support intelligent traffic signals.

## 12.12 Electronics Industry

Applications include:

- printed circuit board inspection;
- solder-joint inspection;
- component-presence verification;
- chip alignment;
- connector-pin inspection; and
- detection of microscopic manufacturing defects.

## 12.13 Food and Beverage Industry

Machine vision supports:

- contamination detection;
- portion and size checking;
- color and freshness analysis;
- fill-level inspection;
- label and seal verification;
- foreign-object detection; and
- packaging inspection.

## 12.14 Pharmaceutical Industry

Applications include:

- tablet counting;
- tablet color and shape inspection;
- broken-tablet detection;
- label verification;
- batch-code verification;
- package-seal inspection; and
- checking medicine placement in blister packs.

## 12.15 Textile and Paper Industry

Line-scan systems inspect continuous materials for:

- holes;
- stains;
- tears;
- color variation;
- printing errors;
- weave defects; and
- surface irregularities.

## 12.16 Logistics and Warehousing

Machine vision enables:

- parcel identification;
- barcode reading;
- package-dimension measurement;
- robotic picking;
- damage inspection;
- inventory counting; and
- conveyor sorting.

## 12.17 Retail

Applications include:

- automatic checkout;
- shelf monitoring;
- product recognition;
- stock counting;
- queue analysis; and
- detection of misplaced items.

## 12.18 Remote Sensing and Environmental Monitoring

Images from satellites, drones, or aircraft are analyzed to:

- map land use;
- monitor forests;
- detect floods and fires;
- inspect infrastructure;
- measure urban growth;
- observe glaciers; and
- assess environmental change.

## 12.19 Document Analysis

Machine vision is used for:

- scanning and OCR;
- signature detection;
- form processing;
- cheque reading;
- document classification; and
- verification of identity documents.

## 12.20 Three-Dimensional Inspection

Depth cameras, stereo cameras, laser triangulation, and structured light can produce 3-D information.

Applications include:

- shape measurement;
- volume calculation;
- surface-height inspection;
- robot navigation;
- bin picking; and
- inspection of complex components.

---

# 13. The Four Common Industrial Functions

Many industrial machine-vision tasks can be remembered using the following four categories:

| Function | Meaning | Example |
|---|---|---|
| Guidance | Determine position and orientation to guide equipment | Direct a robot to pick a component |
| Identification | Determine the identity of an object or code | Read a barcode or serial number |
| Gauging | Measure dimensions or geometry | Measure the diameter of a bolt |
| Inspection | Check quality, presence, or defects | Detect a crack or missing cap |

A useful mnemonic is **GIGI**: **Guidance, Identification, Gauging, Inspection**.

---

# 14. Advantages of Machine Vision

## 14.1 High Speed

Machine vision can inspect objects at production-line speed.

## 14.2 Accuracy and Repeatability

It applies the same measurement and decision criteria every time.

## 14.3 Continuous Operation

It can operate for long periods without fatigue, although maintenance and calibration are still necessary.

## 14.4 Non-Contact Inspection

Fragile, hot, moving, or sterile objects can be inspected without physical contact.

## 14.5 Improved Quality

Early defect detection prevents faulty products from reaching customers and can reveal problems in the production process.

## 14.6 Increased Safety

Visual tasks can be automated in hazardous, radioactive, high-temperature, or otherwise unsafe environments.

## 14.7 Traceability

Images, measurements, timestamps, and decisions can be stored as evidence and used for auditing.

## 14.8 Reduced Waste and Cost

Early identification of errors can reduce rework, material waste, returns, and manual inspection effort.

## 14.9 Process Control

Inspection results can be fed back to equipment to correct the process before more defects occur.

---

# 15. Limitations and Challenges

## 15.1 Sensitivity to Illumination

Shadows, reflections, changing sunlight, and uneven brightness can change object appearance.

## 15.2 Variation in Object Appearance

Objects may differ in position, scale, orientation, color, texture, or shape.

## 15.3 Occlusion

One object may partially hide another, making recognition difficult.

## 15.4 Calibration Requirements

Measurement systems must be calibrated so that pixel distances correspond to real-world units.

## 15.5 High Initial Cost

Cameras, lenses, lighting, processors, integration, and specialist development can be expensive.

## 15.6 Processing and Storage Requirements

High-resolution images and video require significant memory, computing power, and bandwidth.

## 15.7 Need for Representative Data

Learning-based systems require suitable training data covering normal cases, defect types, and environmental variation.

## 15.8 False Positives and False Negatives

- A **false positive** occurs when a good object is incorrectly marked defective.
- A **false negative** occurs when a defective object is incorrectly accepted.

In quality control, both errors have costs. The decision threshold should be chosen according to the application risk.

## 15.9 Limited Generalization

A system designed for one product, camera position, or environment may fail when conditions change.

## 15.10 Maintenance

Lenses can become dirty, lights can lose brightness, cameras can move, and machines can vibrate. Regular testing, cleaning, and recalibration are required.

## 15.11 Ethical and Privacy Concerns

Face recognition and surveillance can affect privacy and fairness. Responsible systems require proper authorization, security, transparency, and human oversight.

---

# 16. Factors Affecting Machine-Vision Performance

Performance depends on the complete system, not only the algorithm.

Important factors include:

- lighting stability;
- camera resolution;
- sensor quality;
- focus and depth of field;
- lens distortion;
- object speed;
- exposure time and motion blur;
- contrast between object and background;
- camera calibration;
- processing speed;
- algorithm robustness;
- quality of training data;
- decision threshold; and
- cleanliness and mechanical stability.

### Motion Blur

If the object moves too far while the shutter is open, its image becomes blurred. A shorter exposure reduces motion blur but may also reduce the amount of captured light.

### Accuracy versus Speed

High-resolution images may improve detail but require more processing. System design often involves a trade-off among:

\\[ \text{Accuracy}, \quad \text{Speed}, \quad \text{Cost}, \quad \text{Robustness} \\]

---

# 17. Traditional and Learning-Based Machine Vision

## 17.1 Traditional Rule-Based Vision

Traditional systems use explicitly designed operations and rules.

Example:

1. apply a threshold;
2. locate the object;
3. measure its diameter;
4. accept it if the diameter lies within tolerance.

### Strengths

- easy to understand for simple tasks;
- requires little training data;
- can be fast and predictable; and
- rules are directly linked to measurements.

### Weaknesses

- struggles with large appearance variation;
- requires manual feature and threshold design; and
- can be sensitive to environmental changes.

## 17.2 Learning-Based Vision

Machine-learning systems learn relationships between images or features and output labels from examples.

Deep learning can learn features automatically and is effective for complex defects, object detection, and scene understanding.

### Strengths

- handles complex visual patterns;
- can learn robust features; and
- is suitable when fixed rules are difficult to design.

### Weaknesses

- requires representative data;
- needs training and validation;
- may require more computation; and
- decisions may be harder to explain.

## 17.3 Hybrid Systems

Many practical systems combine both approaches. For example, conventional image processing may first isolate an object, after which a neural network classifies its defect type.

---

# 18. Performance Evaluation

For a pass/fail inspection system, results can be summarized using:

- **True Positive (TP):** Defective item correctly detected.
- **True Negative (TN):** Good item correctly accepted.
- **False Positive (FP):** Good item incorrectly rejected.
- **False Negative (FN):** Defective item incorrectly accepted.

## 18.1 Accuracy

\\[ \text{Accuracy} = \frac{TP+TN}{TP+TN+FP+FN} \\]

## 18.2 Precision

\\[ \text{Precision} = \frac{TP}{TP+FP} \\]

Precision answers: Of the items marked defective, how many were actually defective?

## 18.3 Recall

\\[ \text{Recall} = \frac{TP}{TP+FN} \\]

Recall answers: Of all truly defective items, how many were detected?

## 18.4 Processing Time and Throughput

The system must also meet operational requirements.

If one image requires \\( t \\) seconds to process, the theoretical processing rate is:

\\[ \text{Images per second} = \frac{1}{t} \\]

For \\( t=0.02 \\) seconds:

\\[ \frac{1}{0.02}=50 \text{ images per second} \\]

Real systems must also account for image transfer, communication, and actuator delay.

---

# 19. Important Terms

| Term | Meaning |
|---|---|
| Pixel | Smallest picture element in a digital image |
| Resolution | Number of pixels or level of spatial detail in an image |
| Grayscale image | Image represented by intensity values rather than full color |
| Binary image | Image with two logical values, usually foreground and background |
| Image acquisition | Capturing and transferring an image into a computer |
| Preprocessing | Improving or normalizing an image before analysis |
| Segmentation | Separating the object or region of interest from the image |
| Feature | Measurable property such as area, color, texture, or shape |
| Classification | Assigning an object to a category |
| Pattern recognition | Identifying regularities or known patterns in data |
| Region of interest | Selected image area that contains relevant information |
| Threshold | Value used to divide pixels or scores into categories |
| Calibration | Establishing the relationship between image measurements and real-world values |
| OCR | Converting images of characters into machine-readable text |
| OCV | Verifying that expected characters are printed correctly |
| Smart camera | Camera containing built-in processing and communication capability |
| False positive | Normal object incorrectly classified as defective |
| False negative | Defective object incorrectly classified as normal |

---

# 20. Common Exam Confusions

## Confusion 1: Image Acquisition vs. Preprocessing

- **Acquisition** captures and digitizes the image.
- **Preprocessing** improves the captured image.

## Confusion 2: Segmentation vs. Classification

- **Segmentation** determines where the object or region is.
- **Classification** determines what the object is or which category it belongs to.

## Confusion 3: Feature Extraction vs. Recognition

- **Feature extraction** calculates useful descriptors.
- **Recognition** uses those descriptors to identify or classify the object.

## Confusion 4: Resolution vs. Accuracy

High resolution provides more pixels, but it does not automatically guarantee accurate measurement. Accuracy also depends on calibration, optics, distortion, lighting, focus, and algorithms.

## Confusion 5: Machine Vision vs. Camera

A camera is only one component. A complete machine-vision system includes lighting, optics, image capture, processing, decision logic, communication, and often an actuator.

---

# 21. Exam-Answer Frameworks

## 21.1 How to Answer “Define Machine Vision”

Include three points:

1. automatic acquisition of images;
2. processing and interpretation of visual information; and
3. a decision, measurement, or control action.

### Model 2-Mark Answer

> Machine vision is a technology that enables a computer-controlled machine to capture and analyze images of real-world objects and use the extracted information for inspection, identification, measurement, guidance, or control.

## 21.2 How to Answer “Explain the Steps of Machine Vision”

Use the order:

1. define the task;
2. illuminate and position the scene;
3. acquire the image;
4. preprocess it;
5. segment the object;
6. extract features;
7. recognize or classify;
8. make a decision; and
9. produce an output or action.

For each stage, state its purpose and give one example operation.

## 21.3 How to Answer “Discuss Applications of Machine Vision”

Group applications instead of listing isolated words. A strong answer can cover:

- industrial inspection;
- measurement and gauging;
- robot guidance;
- identification and OCR;
- agriculture;
- healthcare;
- transportation; and
- security.

Give at least one concrete example for each major category.

---

# 22. Model Long-Answer: Steps of Machine Vision

Machine vision enables an automated system to capture, process, interpret, and act upon visual information. Its operation begins with **problem definition**, in which the object, required feature, speed, accuracy, and final action are specified. The object is then positioned under **controlled illumination** so that important details have sufficient contrast.

During **image acquisition**, a camera and lens capture the scene and convert it into a digital image. The image undergoes **preprocessing**, such as noise removal, contrast enhancement, sharpening, or geometric correction. Next, **segmentation** separates the object or defect from the background using techniques such as thresholding, edge detection, or region-based methods.

The system then performs **feature extraction** to calculate useful properties such as area, diameter, color, texture, or orientation. These features are used for **recognition or classification**, where the object is identified or categorized. The result is evaluated during **decision-making**, for example by classifying a product as pass or fail. Finally, the system communicates the result, stores it, displays it, or sends a control signal to a robot or actuator. Thus, machine vision converts a physical scene into an automated decision and action.

---

# 23. Model Long-Answer: Applications of Machine Vision

Machine vision has applications in many fields. In **manufacturing**, it inspects products for cracks, scratches, missing parts, incorrect assembly, fill level, and packaging errors. In **measurement and gauging**, it measures dimensions, gaps, angles, and alignment without touching the object. In **robotics**, it locates objects and gives position and orientation information for pick-and-place, welding, painting, and assembly.

Machine vision also performs **identification** through barcode reading, optical character recognition, serial-number verification, face recognition, and number-plate recognition. In **agriculture**, it detects weeds, crop diseases, ripe fruit, and supports automatic grading. In **healthcare**, it assists with medical-image analysis, cell counting, surgical guidance, and pharmaceutical inspection. In **transportation**, it supports lane detection, traffic monitoring, pedestrian detection, and parking assistance. In **security**, it is used for surveillance, access control, tracking, and intrusion detection.

These applications benefit from machine vision's speed, consistency, non-contact operation, and ability to produce automatic decisions. However, system performance depends on controlled lighting, correct camera selection, reliable algorithms, good calibration, and suitable data.

---

# 24. Possible Exam Questions

## 24.1 Very Short Questions

1. Define machine vision.
2. What is image acquisition?
3. What is a pixel?
4. Define segmentation.
5. What is a feature vector?
6. What is OCR?
7. What is machine-vision calibration?
8. What is thresholding?
9. What is a smart camera?
10. Give two applications of machine vision.
11. What is the purpose of preprocessing?
12. Distinguish a false positive from a false negative.

## 24.2 Short-Answer Questions

1. Differentiate machine vision and computer vision.
2. Explain the role of illumination in machine vision.
3. Compare area-scan and line-scan cameras.
4. Explain image preprocessing with examples.
5. Describe threshold-based segmentation.
6. List and explain four kinds of visual features.
7. State four advantages of machine vision.
8. State four limitations of machine vision.
9. Explain the use of machine vision in agriculture.
10. Explain the four industrial functions: guidance, identification, gauging, and inspection.

## 24.3 Long-Answer Questions

1. Define machine vision and explain its complete architecture with a diagram.
2. Explain the steps of machine vision in detail.
3. Discuss the applications of machine vision in different fields with examples.
4. Describe the components of a machine-vision system and the function of each.
5. Compare human vision and machine vision, including advantages and limitations.
6. Explain an automated quality-inspection system using the machine-vision pipeline.
7. Discuss traditional rule-based and learning-based machine-vision systems.

---

# 25. Practice Questions with Answer Points

## Question 1: Why is illumination considered a critical part of machine vision?

**Answer points:**

- It determines how the object appears to the camera.
- It controls contrast between object and background.
- It can reveal or hide surface defects.
- Stable illumination improves repeatability.
- Correct lighting reduces the complexity of later processing.
- Different tasks require front, back, diffuse, dark-field, or structured lighting.

## Question 2: Explain segmentation using a bottle-inspection example.

**Answer points:**

- Segmentation separates relevant pixels from the background.
- In bottle inspection, thresholding may isolate the liquid region.
- The boundary of the liquid region gives the fill level.
- Other segmented regions may represent the cap, label, or crack.
- Incorrect segmentation leads to incorrect measurements and decisions.

## Question 3: Why is machine vision suitable for industrial inspection?

**Answer points:**

- high speed;
- repeatable decisions;
- precise non-contact measurement;
- continuous operation;
- integration with automated machinery;
- storage of inspection evidence; and
- improved safety and product quality.

## Question 4: What is the difference between feature extraction and classification?

**Answer points:**

- Feature extraction converts the object into measurable descriptors.
- Examples are area, diameter, color, texture, and circularity.
- Classification uses those features to assign a label.
- Example: diameter and color are features; Grade A, Grade B, and Reject are classes.

---

# 26. Quick Revision Sheet

## Definition

Machine vision is the automated capture, processing, interpretation, and use of images for inspection, measurement, recognition, guidance, or control.

## Core Flow

\\[ \text{Acquire} \rightarrow \text{Preprocess} \rightarrow \text{Segment} \rightarrow \text{Extract Features} \rightarrow \text{Recognize} \rightarrow \text{Decide} \rightarrow \text{Act} \\]

## Main Components

- object or scene;
- lighting;
- lens;
- camera;
- trigger;
- acquisition interface;
- processor;
- software;
- communication interface; and
- actuator.

## Four Industrial Functions

- Guidance
- Identification
- Gauging
- Inspection

## Major Applications

- quality inspection;
- dimensional measurement;
- robot guidance;
- OCR and code reading;
- sorting and grading;
- healthcare;
- agriculture;
- traffic and autonomous vehicles;
- security and surveillance;
- logistics; and
- remote sensing.

## Main Advantages

- fast;
- accurate and repeatable;
- non-contact;
- continuous;
- safe;
- traceable; and
- easy to integrate with automation.

## Main Challenges

- changing illumination;
- reflections and shadows;
- occlusion;
- object variation;
- calibration;
- motion blur;
- data and computation requirements;
- false decisions; and
- maintenance.

---

# 27. One-Minute Memory Map

Remember machine vision as **S-I-P-S-F-R-D-A**:

1. **S**et up the scene
2. **I**mage acquisition
3. **P**reprocessing
4. **S**egmentation
5. **F**eature extraction
6. **R**ecognition
7. **D**ecision
8. **A**ction
