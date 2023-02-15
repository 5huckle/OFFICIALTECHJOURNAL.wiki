## Intro

This milestone mainly focused on the creation and set up of Active Directory on a newly provisioned Windows 2019 Server VM created in our ESXi host environment.

### Setup

I followed [this](https://drive.google.com/file/d/1Vi1lqm2gzWTyWyYnkAfKW7Rsj3C7-lWE/view) video for setup, however I did encounter a number of issues that were not specified in the video so let me specify them. 

* SSH is not enabled by default, to enable it you have to go to Host Devices (left taskbar) > Actions (top middle taskbar) > Services > Enable SSH

<img width="1673" alt="Screen Shot 2023-02-08 at 12 41 26 PM" src="https://user-images.githubusercontent.com/71235453/217609360-f42eb805-2d5e-4c16-b94e-2e5322994fcf.png">

* Make sure to double check your setup with the video, ensure it is the right operating system and all the settings are configured the same way

* If you get a recurring blue screen, keep attempting to uninstall and reinstall the correct ISO file using wget via ssh, try fidgeting with it until it works. That was how we fixed it the first time, no ascertainable cause. 

## Server Setup

For Setting up my AD Server, I followed [this](https://drive.google.com/file/d/1Vi1lqm2gzWTyWyYnkAfKW7Rsj3C7-lWE/view) video.

## Active Directory Setup

Active Directory was intended to be set up through the GUI for this assignment to save time on future assignments, however I fell behind and I can't spare that time so I am just going to manually do everything via GUI and then create a script in the future if needed.

## Requirements
