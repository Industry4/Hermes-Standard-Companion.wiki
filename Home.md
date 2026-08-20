**The Hermes Standard Companion (FELIX) is a [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/) preloaded with [Multiplug](https://www.multiplug.app/) and [MultiPlug.Ext.Hermes](https://github.com/Industry4/MultiPlug.Ext.Hermes/wiki) software for use to integrate with OEM SMT Machines or Machines running a [PLC](https://en.wikipedia.org/wiki/Programmable_logic_controller) to support [IPC-HERMES-9852](https://www.the-hermes-standard.info/).**

<p align="center">
  <img src="https://github.com/user-attachments/assets/8a5a7e35-d077-4f3f-adab-ce8221a3e01c" />
</p>

Product details can be found at [the-hermes-standard-companion.info](https://www.the-hermes-standard-companion.info/). Buy from a product [Distributor](https://www.4ir.uk/products/distributors/).

## Example Software Integration

**This product requires software integration to a PLC or third party system.**

We use the [REST API](https://github.com/Industry4/MultiPlug.Ext.Hermes/wiki/REST-API) to update Inbound (from the Machine) SMEMA states and Raw Network sockets to send Outbound (to the machine) SMEMA states changes using bespoke and unique messages defined by the User. We can also use the REST API to update Board Record Data and to get the initial SMEMA states on software start-up/initialisation.

<img width="752" height="316" alt="583349794-2b525433-b537-4032-b515-a43bbb9cc137" src="https://github.com/user-attachments/assets/265a4bf9-fb79-4886-ba71-79413af0ac8f" />

For more information see [this page](https://github.com/Industry4/SMEMA-Hermes-Adaptor/issues/9)



## Software Wiki
The software that runs on the Hermes Standard Companion has **[it's own Wiki page](https://github.com/Industry4/MultiPlug.Ext.Hermes/wiki)** and software related tutorials will be populated there.

* [List of **Open** Software Enhancements and Issues](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues)
* [List of **Completed** Software Enhancements and Issues in previous versions](https://github.com/Industry4/MultiPlug.Ext.Hermes/milestones?state=closed)

## Power Supply
* USB-C 5.1V 5A PD (Power Delivery)
* [UK - MPN SC1154](https://www.digikey.com/en/products/detail/raspberry-pi/SC1154/21658268) 
* [EU - MPN SC1408](https://www.digikey.com/en/products/detail/raspberry-pi/SC1408/21658273)
* [USA - MPN SC1158](https://www.digikey.com/en/products/detail/raspberry-pi/SC1158/21658259)

## MultiPlug.Ext.Hermes Software Extension
The Adaptor's main MultiPlug extension is MultiPlug.Ext.Hermes and it has it's own Support pages:
### Setup & Tutorials
* [MultiPlug.Ext.Hermes Wiki](https://github.com/Industry4/MultiPlug.Ext.Hermes/wiki)
### Software Bugs & Roadmap Enhancements
* [MultiPlug.Ext.Hermes Issues](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues)
### Software Licensing
* [4IR.UK Licensing Portal](https://www.4ir.uk/support/licensing/hermes/)
1. You will need the **License key**, which can be found as the UUID on the page `/extensions/multiplug.ext.raspi.config/hat/`
2. and the **Device ID** which can be found on the page `/extensions/multiplug.ext.hermes/about/` or just click the link 'Get a License via a software reseller' on that page.

## MultiPlug Edge Computing Platform
The Adaptor's platform software is [MultiPlug](https://www.multiplug.app/) and it has it's own Support pages:
### Setup & Tutorials
* [MultiPlug Wiki](https://github.com/British-Systems/MultiPlug/wiki)
### Software Bugs & Roadmap Enhancements
* [MultiPlug Issues](https://github.com/British-Systems/MultiPlug/issues)

## Recipes
Recipes are the configurations for the individual MultiPlug Extensions which builds up the software solution of the Adaptor. They can be downloaded from a MultiPlug instance to keep as a backup or a golden recipe for other installations. Recipes can then be sideloaded (restored) using the same process. The Extension Multiplug.Ext.Recipe.File provides this functionality. Quick start Recipes are available to download below.

* [Quick start Recipes](MultiPlug-Recipes)
* [How to Wipe all Settings (Recipes) and Load Factory Defaults](How-to-Wipe-all-Settings-(Recipes)-and-Load-Factory-Defaults)

### More Support
We are always happy to support your installation and provide ongoing support. Do you have a software improvement suggestion? You can contact us on the following email:

![image](https://github.com/user-attachments/assets/b5738c8c-0570-40e7-ac09-0794ee52a54d)