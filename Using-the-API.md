
***

# Using the API

The process of insertion of events occurs in two steps: in the first the construction of the object associated to the event is performed and in the second the insertion of the event in the triple store. 
All the triples are sent to data base  using XML Schema (XSD) formats. In this format the decimal number separator is a point character (.).

You should ensure that this is the separator used in your operating system. As a suggestion, enter the following command line at the beginning of your main code:

``Thread.CurrentThread.CurrentCulture = CultureInfo.CreateSpecificCulture("");   // to ensure point as separator in decimal numbers``



## DotNetRDF library

The OntSenseCSharpAPI API uses the DotNetRDF library (http://www.dotnetrdf.org) to access the triple store.
The procedure for installing this library is available at:
https://github.com/dotnetrdf/dotnetrdf/wiki/UserGuide-Getting-Started
As an example, if you are using Microsoft Visual Studio  you should indicate that you are using the library through the NUGet package manager. This indication is made in each new project by accessing the textual menu "Project-> Package NuGet .."

## Example of Vision object perception insertion

            Thread.CurrentThread.CurrentCulture = CultureInfo.CreateSpecificCulture("");
            CartesianPos cPos = new CartesianPos(0.35, 0.36, 0.37);     // creates a CartesianPos object with (x,y,z) = (0.35, 0.36, 0.37)
            RGBValue rgb = new RGBValue(0.45, 0.46, 0.47);              // creates a  RGBValue value with (red, green, blue) = (0.45, 0.46, 0.47)
            Thing thing = new Thing(
                123456789,                                              // object  identifier
                "salmon",                                               // internal object tag, 
                rgb,                                                    // color in RGBValue 
                cPos,                                                   // CartesianPos
                PhysicalState.noneState,                                // object Phisical State
                Material.organicMaterial,                               // object Material type
                "http://dbpedia.org/resource/Salmon");                  // URI associated with the object

            RobotVision rVision = new RobotVision(DateTime.Now, thing);         // creates a RobotVision object  seen at this very moment

            try
            {                                           // Try to access a resource.
                rVision.insert();                       // using dotNetRDF library inserts the information in the triple store
            }


            catch (Exception e)
            {

                Console.WriteLine(e);                   // change for your: LogError(e);     // Call a custom error logging procedure.
                throw;                                  // Re-throw the error. It is likely to interrupt the simulator
            }





## Example of Human object perception insertion

            Thread.CurrentThread.CurrentCulture = CultureInfo.CreateSpecificCulture("");   // to ensure point as separator in decimal numbers
            CartesianPos cPos = new CartesianPos(0.25, 0.326, 0.27);        // creates a CartesianPos object with (x,y,z) = (0.25, 0.326, 0.27))
            RGBValue rgb = new RGBValue(0.25, 0.326, 0.27);             // creates a  RGBValue value with (red, green, blue) = (0.25, 0.326, 0.27))
            Human human = new Human(
                987654321,                              // object  identifier
                "mariana",                              // internal object tag, 
                rgb,                                    // color in RGBValue 
                cPos,                                   // CartesianPos
                PhysicalState.noneState,               // object Phisical State
                Material.organicMaterial,              // object Material type
                "http:http://dbpedia.org/page/Human",   // URI associated with the human 
                EmotionalState.happinessEmotion);      // human emotional state

            RobotVision rVision = new RobotVision(DateTime.Now, human);         // creates a RobotVision object  seen at this very moment

            try                                         // Try to access a resource.
            {
                rVision.insert();                       // using dotNetRDF library inserts the information in the triple store
            }

            catch (Exception e)
            {
                Console.WriteLine(e);                   // change for your: LogError(e);     // Call a custom error logging procedure.
                throw;                                  // Re-throw the error. It is likely to interrupt the simulator
            }

## Example of Robot object perception insertion

            Thread.CurrentThread.CurrentCulture = CultureInfo.CreateSpecificCulture("");   // to ensure point as separator in decimal numbers
            CartesianPos cPos = new CartesianPos(0.25, 0.326, 0.27);        // creates a CartesianPos object with (x,y,z) = (0.25, 0.326, 0.27))
            RGBValue rgb = new RGBValue(0.25, 0.326, 0.27);             // creates a  RGBValue value with (red, green, blue) = (0.25, 0.326, 0.27))
            Robot robot = new Robot(
                987654321,                             // object  identifier
                "disprosio",                           // internal object tag, 
                rgb,                                   // color in RGBValue 
                cPos,                                  // CartesianPos
                PhysicalState.noneState,               // object Phisical State
                Material.organicMaterial,              // object Material type
                "http://dbpedia.org/page/Robot");      // URI associated with the robot 


            RobotVision rVision = new RobotVision(DateTime.Now, robot);         // creates a RobotVision object  seen at this very moment

            try                                         // Try to access a resource.
            {
                rVision.insert();                       // using dotNetRDF library inserts the information in the triple store
            }

            catch (Exception e)
            {
                Console.WriteLine(e);                   // change for your: LogError(e);     // Call a custom error logging procedure.
                throw;                                  // Re-throw the error. It is likely to interrupt the simulator
            }

## Example of Hearing  with  an object generating the event

        Thread.CurrentThread.CurrentCulture = CultureInfo.CreateSpecificCulture("");   // to ensure point as separator in decimal numbers                
            Thread.CurrentThread.CurrentCulture = CultureInfo.CreateSpecificCulture("");   // to ensure point as separator in decimal numbers                
            RobotHear rh1 = new RobotHear(
                    DateTime.Now,                           // the event occurs now
                    1111222233,                             // object  identifier
                    HearingAttribute.musicSound,           // I heard a beautiful music
                    0.5,                                    // the volume is in the middle
                    "What A Wonderful World");              // sound detail

            try                                         // Try to access a resource.
            {
                rh1.insert();                       // using dotNetRDF library inserts the information in the triple store
            }

            catch (Exception e)
            {
                Console.WriteLine(e);                   // change for your: LogError(e);     // Call a custom error logging procedure.
                throw;                                  // Re-throw the error. It is likely to interrupt the simulator
            }




## Example of Hearing  only with a location position

            Thread.CurrentThread.CurrentCulture = CultureInfo.CreateSpecificCulture("");   // to ensure point as separator in decimal numbers
            CartesianPos cPos = new CartesianPos(0.50, 0.51, 0.52);     // creates a CartesianPos object with (x,y,z) = (0.15, 0.16, 0.17))
            RobotHear rh2 = new RobotHear(
                DateTime.Now,                           // the event occurs now
                cPos,                                   // source position
                HearingAttribute.musicSound,           // I heard a beautiful music
                0.8,                                    // the volume is in the middle
                "Don't worry be Happy");                // sound detail

            try                                         // Try to access a resource.
            {
                rh2.insert();                       // using dotNetRDF library inserts the information in the triple store
            }

            catch (Exception e)
            {
                Console.WriteLine(e);                   // change for your: LogError(e);     // Call a custom error logging procedure.
                throw;                                  // Re-throw the error. It is likely to interrupt the simulator
            }



