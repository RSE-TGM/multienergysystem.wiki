The library is divided into three main packages: DistrictHeatingNetwork, H2GasFacility and TestFacility.
The structure and packages will be presented in the following sections.


# District Heating Network
This packages contains the models for a district heating network. The medium considered here is water and there are several models for the water: liquid, ideal liquid, liquid with varying $c_p$ and liquid with varying density.

# H2GasFacility
This packages contains the models for simulation and control of natural gas systems. 

The library package is organized into the following key components:
* **Interfaces:** Contains the base definitions for connectors and ports.
* **Sources:** Houses models for various sources, such as mass flow and pressure.
* **Media:** Includes medium models used throughout the system.
* **Components:** Features models for essential elements like valves, pipes, and manifolds.
* **Tests:** Contains test cases for individual components, mediums, and both simple and complex network configurations.
* **Types:** Defines variable types used within the code.
* **Data:** Reserved for handling dataset storage and management.
* **Sensors:** Encompasses sensor models used in the "H2GasFacility" package.

## Sources

### SourcePressure:
This component defines the source pressure for gas flows and maintains a fixed outlet pressure. When the resistance R is set to zero, the pressure source operates ideally. However, if R is greater than zero, the outlet pressure decreases proportionally to the outgoing flowrate, as described in the following equation.
 
$$
    p_{out} = p - \Dot{m}R;
$$

The pressure, temperature, and mass fraction vector can also be supplied via external inputs. This is achieved by setting the corresponding _use\_in\_XX_ parameter to true and connecting an external signal to the relevant input connector.

### SourceFlow:
This component defines the source mass flow for gas flows and maintains a fixed outlet mass flow. When the hydraulic resistance G is set to zero, the
flow source operates ideally. However, if G is greater than zero, the outlet
mass flow decreases proportionally to the outgoing pressure, as described by the following equation.

$$
    \Dot{m}_{out} = -\Dot{m}_0 + (p_{out} - p_0)G
$$

The mass flow, temperature, and mass fraction vector can also be supplied via external inputs. This is achieved by setting the corresponding _use\_in\_XX_ parameter to true and connecting an external signal to the relevant input connector.

### SinkPressure:

### SinkFlow:

# TestFacility
This package is utilized to analyze the components, systems, and configurations of RSE’s district heating network, employing real-world data.