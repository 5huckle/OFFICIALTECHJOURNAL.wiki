# Intro

The purpose of this milestone is going to be creating a powershell module that is capable of executing something.

I followed [this](https://docs.google.com/document/d/1avQsHJE68A-znwjsP7YhQ_WI_Q9WXnDYJt_2qUdjw8g/edit) guide for downloading and setting up a license key.

[Powershell Code](https://github.com/5huckle/OFFICIALTECHJOURNAL/tree/main/modules/480-utils)

[Deliverable Video](https://drive.google.com/file/d/1BvqMkLRW9tQ4drqdUzupzhNJrO3A_PqB/view?usp=sharing)

* Requirements for Milestone 5

  * license vcenter and vsphere/esxi using these [instructions](https://docs.google.com/document/d/1avQsHJE68A-znwjsP7YhQ_WI_Q9WXnDYJt_2qUdjw8g/edit?usp=sharing)
  * Install vscode on xubuntu-wan as well as the powershell extension
  * Build a module skeleton as described [here](https://drive.google.com/file/d/1kbNHpB3e33u4uKJHXUu23PisHxQAWj9y/view?usp=sharing)
  * Implement or improve upon the functions demonstrated
  * Using what you know about PowerCLI now add functions to your 480Utils.psm1 module that allow you to do the following:
    * Create a linked or full clone 

Note, a full clone should be made from the "Base Snapshot" (which implies you create a temporary linked clone).  This is ideal for "live systems" that have a base snapshot in them like Server 2019 or vyos.

  * A linked clone from the "Base" snapshot
  * Gather other parameters either interactively (Read-Host) or via your configuration file.
  * The esxi server on which this clone is to run
  * The datastore where the clone should be stored
  * It makes sense to ask the user the name of the new clone
  * You should fail gracefully and let the user know if any parameters are in error.
 Optional Features
* set the new vm's network adapters to a network of your choice.
* power the vm on 

My notes for this milestone are all uploaded via github desktop to the code section of my tech journal. 