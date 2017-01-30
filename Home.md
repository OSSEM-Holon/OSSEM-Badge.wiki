# OSSEM-Badge
An attempt at making a badge. Although we say "badge" here like it's a DEFCON badge, this is more of a learning platform for OSSEM. This is the repository where members of OSSEM can get the OSSEM badge firmware and share their own spin on their firmware. More importantly members can explore programming, electronic basics and many other topics. The idea here is to keep this project completely open for the OSSEM community to learn, teach and play. 

## How this repository is organized
It was decided that this project should focus on one component at a time. For example, the first lesson focuses on an OLED LCD screen. A **minimum** of two weeks will be spent understanding the OLED LCD and how to interface with it (libraries, I2C, etc.). Of course this approach can change as members see fit! The other components of the badge will follow a similar pattern learning each component. It is not necessary to have a *deep* understanding of the components. 


## Required Hardware
The hardware required for the badge development is:

- [STM32F103C8T6](https://www.amazon.com/gp/product/B01DLIJOAO/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
- [ST-Link
  v2](https://www.amazon.com/Qunqi-ST-LINK-STLINK-debugger-programmer/dp/B016ZPNEYC/ref=sr\_1\_1?s=industrial&ie=UTF8&qid=1484330473&sr=1-1&keywords=st-link+v2)
- Since the agreed upon first objective for this project is to understand how to
  write and interface with the LCD, you will need [SSD1306
  OLED](https://www.amazon.com/Diymall-Serial-128x64-Display-Arduino/dp/B00O2LKEW2/ref=sr_1_1?s=industrial&ie=UTF8&qid=1484331448&sr=1-1&keywords=ssd1306+oled)
- A various collection of
  [resistors](https://www.amazon.com/E-Projects-EPC-103-Value-Resistor-Kit/dp/B00E9YQQSS/ref=sr_1_3?s=industrial&ie=UTF8&qid=1484331498&sr=1-3&keywords=resistors)
- [Breadboard](https://www.amazon.com/eBoot-Experiment-Solderless-Breadboard-400-Points/dp/B01MG5IPUX/ref=sr_1_1?s=industrial&ie=UTF8&qid=1484331573&sr=1-1-spons&keywords=breadboard&psc=1)
. The bigger the better.
- Some jumper cables. No, not those jumper cables.
  [These](https://www.amazon.com/Breadboard-Jumper-Wire-75pcs-pack/dp/B0040DEI9M)
  jumper cables. It helps to get an assorted mix of male-male, female-male and
  female-male. 

**NOTE**: The above hardware list will continue to evolve over the course of this project.

All of the above are links to Amazon. Some other good sources for these parts
are Digikey, Mouser and Ebay. These are only some of the places to acquire the
necessary parts.


# Setup
An effort has/will be made to ensure that users/developers are able to
learn on different operating systems. Currently the following operating systems
have a setup guide:
## Different OS Guides
### Windows
- [Windows 7/10](docs/windows-badge-setup-how-to.md)

### Linux
- [Ubuntu 16.04](docs/ubuntu-badge-setup-how-to.md)

## Eclipse
A work in progress guide for setting up [Eclipse](docs/eclipse_setup.md). If you
find issues with the guide or if something is not clear contact either @gaterbyte
or @steve-offutt.

## ST-Link Hook-Up
To hook up the ST-Link V2 to the STM32F103C9T6 board we have to have some female
to female jumpers. If you don't already have some available bum some from
@steve-offutt :-P

The way we hook up the ST-Link is as follows:

| ST-Link V2       |  STM32F103C8T6  |
| :----------:     | :-------------: |
| VCC/VDD          | 3.3V Header Pin |
| GND              | GND             |
| CLK/SCK          | DCLK            |
| SWD              | DIO             |

**WARNING:** If you are unsure about your wiring, **ASK SOMEONE!!** You can
fry potentially fry your board. It is worth asking before plugging into random
ports! You have been warned. 

# Lessons
[Lesson 1](docs/lesson1.md)
