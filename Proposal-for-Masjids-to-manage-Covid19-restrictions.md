# Covid19 Masjid Reopen

## Goal

The goal of this project is to provide a repository of tools For masjids to reopen with Covid19 restrictions in place. High level restrictions masjids are looking to solve for:

1) Reduced capacity compared to normal occupancy. With Social Distancing rules in place, masjids are generally looking at significantly reduced capacity. This requires masjids to manage the musalis to avoid overcrowding. 

2) Ability to keep a record of all musalis coming in for salah with the ability to contact them. 

## Design Objectives

* Build a solution that is accessible for all musalis without creating any requirement like having a smart phone. 

* No centralized repository of data across masjids to be able to track musalis.

* Open source all technology so community can review it and improve on it. 

## Proposal

* Use VCard based QR code as the fundamental way to exchange record of musalis. 
* Provide tooling to generate QR code, scan QR code and keep the information local to the masjid. 
* Use local databases like masjid specific Google Spreadsheets to keep all of this data masjid local.
* Since the solution is all standards based any one can build support through additional applications/tools. 

## Musali Journey

## Setup
* Use the QR Tool Generator to enter Name, Email Address and Phone number. 
* Store the generated number on device as a photo (ideally as Wallpaper so it is accessible). 
* Have a kiosk in masjid with a printer so folks who do not have access to tech, can do this at masjid. Once it is printed, they can bring the same paper every day. 


## Planning to visit (Optional, only required if Masjid is using reservations). 
* Few hours before the salah, reserve a slot. This will create a new row in the spreadsheet. Once all slots are booked, musalis will know about the status of the masjid and will not be able to access masjid. 

## Upon arrival at the masjid
* Present the generated QR code to the scanner to confirm the attendance.
* This could be done at a kiosk or a human with a scanner. 

## Masjid Admin Journey

* Contacting musalis for a given salah can be done by opening the Google spreadsheet and looking at the available contact information. 
* Build tools to automate the notification as well so masjid admins do not need to manually send alerts. 
* For folks unable to use reservation system, Masjids can allocate some reserved slots.

## Data Storage

* Data is stored in distributed in spreadsheets that only Masjid Admins can access. 
* QR code data is only local on the musali device. 

## Masjid Setup

 Enroll each masjid to configure the following

*     Spreadsheet folder home.
*    Configuration of the masjid should also be in the spreadsheet. Configurable attributes are capacity, rules around how early check in available. 
*    Each masjid to have a unique URL that is using Plus Code of the masjid (https://plus.codes)
*    What authentication is required to access the screening tools? Maybe a password that is in the masjid configuration sheet also? 
  

## How to enroll new masjid
   * Setup a new folder on google drive. 
   * Copy configuration sheet publicly available to the masjid specific folder masjid just created. 
   * Add the mapping of google folder to masjid registry using plus code. 
   * Share the google folder with the platform drive account so platform can read/write data

## Conclusion: 

Objective is to facilitate the requirements with low tech solution so that it is inclusive and does not require people to own smart phone. With smart phone, we can build better tooling but that shouldn't be a barrier. 