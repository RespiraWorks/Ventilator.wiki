We use an open-source tool called [WireViz](https://github.com/formatc1702/WireViz) to design and document wire harnesses.  This page gives a brief tutorial on how we use WireViz at RespiraWorks.  For full documentation on the WireViz tool, go it its github page.

## How to install WireViz:
* Install [Python](https://www.python.org/downloads/) 3.7 or greater
* Install [GraphViz](https://graphviz.org/download/)
* Ensure Python is in your system PATH variable.
* Run the command `pip3 install wireviz`

## Step 1:
* Start a new branch in git for your new harness.

## Step 2: Gather information and create parts in the RW parts directory
* Find your part numbers, datasheets, and pinouts for each connector or termination in the harness.
* Wire type, gauge, and part numbers for the harness.
* Intended connectivity for the harness.
* For each connector, terminal, wire, or crimp contact, check if a part number exists in /master/docs/purchasing/parts.json.
* If not, add a new part entry and assign it a RespiraWorks part number.
* Remember, if your connector uses separately populated contacts, make sure those are in the json file too.
* This is what a json part entry looks like:
```
{
    "pn": "ec-dinf4",
    "notes": "4-PIN DIN Power input port",
    "manufacturer": "Kycon",
    "mpn": "KPJX-PM-4S",
    "avg_price": 3.13,
    "price_unit": "",
    "sources": [
      {
        "supplier": "DigiKey",
        "spn": "2092-KPJX-PM-4S-ND",
        "price": 3.13,
        "price_units": 1,
        "url": "https://www.digikey.com/en/products/detail/kycon-inc/KPJX-PM-4S/9990081"
      }
    ]
  },
```

## Step 3: Create a blank [harness name].yml text file or start by copying an existing one
* Names should be descriptive of the harness function, unique, and contain no spaces.
* Place this file within the Ventilator/docs/wiring folder
* WireViz YAML files have a structure that looks like this.  In the next steps we will start building up this structure.
```
connectors:
  
cables:

connections:
```

## Step 3: Define the endpoints (i.e. connectors and terminals)
* Each endpoint in the WireViz YAML file has a designator X1, X2, X3, etc.
* Create an entry for each connector.
* For RespiraWorks, please at minimum use the pn, pincount, pinlabels, and type fields.  The other fields are optional, but the more information you put here the more useful the documentation will be.  
* The image field is optional, but can be used where a clarifying image, such as that of the connector pinout, or special assembly drawing, might be useful.  If using this, make sure to put this image in the docs/wiring/images/ folder, and make it an appropriate size and resolution for the repo.
* When defining connectors that use separately installed contacts, add an `additional_components:` section to the connector definition.
```
connections: 
  X1:
    pn: ec-microfit-f-wire-2x2                       # RW part number from purchasing JSON file
    pincount: 4                                      # number of pins in the connector
    pinlabels: [GND, +24V, GND, +24V]                # names for the signal on the connector
    type: 2x2-pin Molex Micro-Fit 3.0                # connector type
    subtype: female                                  # connector sub-type
    mpn: 43025-0400                                  # manufacturer part number
    manufacturer: Molex                              # manufacturer
    image:                                           # optional image
      src: ./images/Molex-Micro-Fit-2x2-pinout.png         # path to the image file
      caption: Reference Pinout, view from mating face     # text to display below the image
      bgcolor: WH                                          # Background color of entry
      width: 200                                           # range: 1~65535; unit: points
    additional_components:                           # defines additional components such as contacts
      type: crimp                                    # additional component type
      subtype: Micro-Fit 3.0 Crimp Female 24-30awg   # additional component name 
      qty_multiplier: populated                      # this multiples by the number of connector instances for the BOM
      manufacturer: Molex                            # additional component manufacturer
      mpn: 43030-0002                                # additional component part number
      pn: ec-microfit-crimp-f-24-30                  # RW part number
```

## Step 4: Define the wires and assign part numbers
* Define each cable as W1, W2, W3, etc. in the cables section.
* Note that all wires in each cable will be the same length.
* If you need different lengths of wire, you can create multiple cables and connect more than one to a single connector, in next step.
* Definite the part numbers, gauge, and color.
* Here is a sample wire definition:
```
cables:
  W1:
    pn: ew-pre2
    wirecount: 2
    type: Molex pre-crimped Mega-Fit
    mpn: 0797582038
    manufacturer: Molex
    # more cable parameters:
    length: 0.3
    gauge: 16 AWG
    show_equiv: true # auto-calculate AWG equivalent
    colors: [BK, BK]
```

## Step 5: Define the connectivity

## Step 6: Run WireViz

## Step 7: Move the outputs to the docs folder
* Ventilator/docs/wiring
