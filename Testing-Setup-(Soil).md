## Testing setup (Soil)
![embed](https://github.com/eg4301/Agritech/assets/117057748/df737ca7-9be0-45a1-b464-e7584da2207f)
The purpose of this set up is to find the **optimum nutrition** required by your crop by your **soil type**, at various **stages** of plant growth.   
  


You can find the draw.io of this file [here](../blob/main/Diagrams/Ref%20design) under **Rooftop Testing Setup 1**, and turn on and off layers using `CTRL + SHIFT + L`.


### Electrical Subsystems 
<!-- Refer to [this page](https://github.com/eg4301/Agritech/wiki/1.1-Hardware#subsystem-guide) for explanations and help regarding the subsystems. -->

![IS401_Sampling_Chamber_001.pdf](https://github.com/eg4301/Agritech/assets/117057748/df28af8b-8beb-4488-955a-81303742e6bc)

[Click here for a clearer schematic diagram](../blob/main/Diagrams/Ref%20design/IS401_Sampling_Chamber_001.pdf)


<Pic of real board here>


### Bill of Materials
[You can find the full BOM here](../blob/main/BOM.xlsx)

### Component selection 

| Type     | Item | Considerations | Description |
| -------- | ---- |  ------------- |     ---    |
| Electronics  | Power supply | Voltage outputs | Voltage requirements for sensors, pumps and microcontroller (whether they require 5V, 12V, 240V A.C etc.)        |
| Sensor |  | Communication Protocol | Whether it is _Analog_, _I2C_ or _RS485_ etc |
|  |  | Use conditions | Whether it is soil-based sensor or water-based sensor |
| Pump | Peristaltic Pump | Flowrate | Whether flowrate is sufficient for dripper output in system |
| Others | Dripper | Flowrate | Dripper flowrate, for resolution of data |