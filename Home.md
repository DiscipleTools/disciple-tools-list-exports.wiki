[![Build Status](https://api.travis-ci.com/DiscipleTools/disciple-tools-list-exports.svg?branch=master)](https://travis-ci.com/DiscipleTools/disciple-tools-list-export)

# Disciple Tools - List Export

Bulk export your contact list to blind batch emails (BCC), CSV, a phone list, or a map.

This plugin adds a tile which allows you to export the contact list to blind carbon copy (BCC) email list, a phone list, a CSV, or a high quality map. 

---
## Example of the Tile

This tile is added to the left side of the Contacts list menu. Once you have created your list by using default or custom filters, you can select the type of export. 

![tile](https://raw.githubusercontent.com/DiscipleTools/disciple-tools-list-exports/master/documentation/list-exports.png)


## Example of the BCC email list page

The purpose of the BCC email tool is to create a list of contact you want to communicate with and to create a BCC email that hide the email addresses from the recipients. This allows you to use your default email client to distribute a bulk communication and it will come from your email address and replies will come to your email address. Because BCC is not recommended beyond 50 addresses, the export groups the addresses into groups of 50. It also lists what contacts do not have addresses and are not included in the export.


![bcc](https://raw.githubusercontent.com/DiscipleTools/disciple-tools-list-exports/master/documentation/bcc.png)

In the example above, when you click the button "Open Group 1", this will load the addresses into your default email client (either your online email or local software. Whatever your computer is set to open when clicking an email link.)

If you click the link to show addresses, you can copy these and take them into your client manually.


## Example of the Phone List

You can highlight and copy the list of phone numbers and paste them into WhatsApp, Messages, Signal, or your texting app. This allows for a fast way to build a group conversation. At the bottom of the list (or if you click the link "Full List" to collapse it), the number of contacts without a phone number is listed.

![phone](https://raw.githubusercontent.com/DiscipleTools/disciple-tools-list-exports/master/documentation/phone-collapsed.png)

![phone](https://raw.githubusercontent.com/DiscipleTools/disciple-tools-list-exports/master/documentation/phone.png)


## Example of the CSV export

This is a simple csv export which is designed for copy and pasting this list into other applications like Mailchimp. The export is formatted in proper csv format and could be pasted into Google Docs or Excel as well. 

![csv](https://raw.githubusercontent.com/DiscipleTools/disciple-tools-list-exports/master/documentation/csv.png)


## Example of the Map (Mapbox Key Required)

This map visualization of your contact list is extremely powerful for understanding where your custom list is geographically. The totals at the top of the map indicate how many contacts have been mapped and how many do not have any known geolocated address. The Mapbox key is required to enable the points map. 

If the number of contacts is over 100, then the points on the map must be hovered over in order to see the details of the contact. If the list is less than 100, then the contact details box is enabled for all the contacts. If you click the map, you can close all the boxes. If you hover or click the contact point you can open the details box.


![map](https://raw.githubusercontent.com/DiscipleTools/disciple-tools-list-exports/master/documentation/map.png)


The plugin adds the capacity to export default or custom filtered contact lists as BCC emails, phone number groups, csv file, and to a points based map. 

The use case for this plugin is when you are catalyzing activity of groups, you can use the standard tags, group connections, or other filter tools to build a custom list. Then export the custom list to a BCC email.

This plugin is not designed to replace MailChimp or other bulk email tools. Generally, exporting a few hundred emails to BCC might cause trouble with your email provider. But when grouping under 100, this tool should be a quick and efficient way to do that.

