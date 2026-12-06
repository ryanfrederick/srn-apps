# srn-apps
Offline JavaScript applications to assist with frequent tasks in school nursing.

## Purpose
These tools were created to simplify and automate some of the frequent and tedious tasks in my work as a school nurse. They are purposefully written 
in HTML and JavaScript in order to run on restricted computers with access to a browser. The code is, admittedly, a kludge to work around some of the security restrictions of offline JavaScript in the browser, mailto links within email clients, etc.

| Title | Description |
|-------|-------------|
| Accommodations | Generates an email to send to teachers with common requested accommodations/supports. |
| Health Information | Collects standard health information and generates a summary. Allows you to edit it before copying and pasting it elsewhere. |
| Contacts | Contact manager designed to support nurses with multiple sites. The file generated is also used for an emailer to determine nurses at school to automatically add a nurse to CC for automated communication. |
| Illness Tracker | Simple program to add student schedules to cross-reference contacts with reportable illness. |
| Bulk Emailer | Sends an editable, saved email message to each person on a list one at a time, and CCs their school nurse from the "Contacts" file. |
| Student Support Strategies | Builds a support strategies document for paraprofessionals using common student characteristics. Preview the document, download it as a PDF or Markdown file, and reopen a saved Markdown file to refill the form. |
| CSV Formatter | Turns a CSV list of names into code-ready lines for the Illness Tracker teacher list or an ePass name/email list. |
| CSV Converter | Converts a class roster CSV into the Red Cross CPR upload format or the format used by the Bulk Emailer. |

## Accommodations
This generates an email to send to teachers with a list of common supports for students. It does not populate the 'To: ' section of the email, allowing the user to manually add recipients.

### Usage
After saving the html file to disk open the file directly from the filesystem or open it in your preferred browser. Complete the form on the top with your name (this is the signature line of the email) and your email address (if you would like to send yourself a bcc'd copy by default). Click save and then bookmark the site in the browser to save that data for default use. The variables are set in the URL.

Enter the student's name (Lastname, Firstname). Select from the option of note types. You may check common supports from the list or add individual supports as you might interpret from a physician's note. Lastly, click generate email to open the email in your desktop email client.

## Health Information
This tool is used to collect necessary health information to support a student in an individualized education plan.

### Usage
After saving the html file to disk open the file directly from the filesystem or open it in your preferred browser. Complete the form on the top with your name (this is the signature line of the summary). Click save and then bookmark the site in the browser to save that data for default use. The variables are set in the URL.

Complete the pertinent data regarding the student. Click 'Generate Health Information Summary' to generate the report in the text area. You may modify the text directly in the text area. Click 'Copy to Clipboard' below the text area to copy the summary and paste it into a permanent place.

## Contacts
This is a contact manager that focuses on allowing multiple sites per contact (nurses in school district for instance). This is designed to make it easy to search contacts by location or name, to import contacts into a cell phone, or map to location listed. The file generated should be moved into the root directory of this application for default use. This file is also referenced by an emailer to determine the email address of contacts by school for automatic emailing. This file generates a file "contacts.js" which it loads by default when in the root directory. Additionally, the STB Emailer program uses this same file to determine the contact to CC. Without this file that program will fail to load recipients.

### Usage
Add contacts and complete the data by adding contact information and site information. Once completed click "Save JS" button to save the contact information. Move the file "contacts.js" to the root directory of the program. You may also create other files and load them instead by clicking "Load JS." Contacts are located on the left pane.

## Illness Tracker
This program helps track ill contacts and cross references them with other ill contacts in a classroom environment. While the teacher information can be put into the program it can be used without modification, with the limitation of not auto-completing teacher name information. This program is not smart enough to catch typographical errors.

### Usage
If you would like to add in your teacher information find the example code block in the source and add it using the template structure.
```
        const teachers = [
            'Lastname, Firstname',
            'Example, Teacher',
        ];
```
Open the application and add the pertinent data. Once students are added you can save the json file to load for future use. In Chrome or Edge, "Save Data" opens a "Save As" window so you can choose the folder, and it remembers the last folder used; other browsers save to the Downloads folder. Consider saving copies of the file with dates so that you can easily roll back if a mistake was made. By default it shows classrooms where there are 2 or more contacts of the same illnesses. You may select "Low Risk" or Green filter to show teachers that have reportable illness greater than 0 in their classroom for each class period. You can search and replace [SCHOOL ID] with your school letters, but this is purely aesthetic.

## Bulk Emailer
This program sends an email one at a time to each person on a list, such as Stop the Bleed (STB) certificate emails to class attendees. For each person it opens the message in your desktop email client and automatically CCs the school nurse for that person's school. It uses the "contacts.js" file from the Contacts program to find the nurse, so put "contacts.js" in the same folder as this program. Without it, emails still open but no nurse is CC'd. Administrative sites (administration center, transportation, etc.) are not CC'd.

### Usage
Open the file in your browser. The first time, enter your name (this is the signature line of the email) and click "Save & Continue." Bookmark the page to save your name for future use. The variables are set in the URL.

Select a CSV file with the columns `lname,fname,email,school`. The CSV Converter can create this file for you with the "STB" output format. One person is shown at a time with their email, school, and the nurse that will be CC'd. Click "Open Email" to open the email, attach the person's certificate, and send it. The program moves to the next person automatically. Use "Skip" or "Back" to move through the list without opening an email. An orange button means no nurse was found or the match is uncertain, so check the CC line before sending.

Edit the subject and body in the "Message" box. Type `{first}`, `{last}` or `{school}` to fill in each person's details. Your name is added as the signature automatically. To keep a message for later, type a name and click "Save message"; pick it from "Saved messages" and click "Load" to use it again. "Set as default" makes the current message the default, and "Restore original default" goes back to the built-in Stop the Bleed message. Saved messages are stored in your browser, so they are only available on the computer and browser where you saved them.

## Student Support Strategies
This tool builds a Student Support Strategies document to help paraprofessionals support students with special needs. It covers student demographics and contacts, health, nursing training and delegation, mobility, social/emotional needs, safety, and communication. The document is written in Markdown, can be previewed as a formatted document, and can be downloaded as a PDF. Everything works offline, including the preview and PDF.

### Usage
Open the file in your browser. Complete the student information and check the items that apply in each section. Add notes in the text boxes as needed. Click "Generate Student Support Strategies" to create the document in the text area at the bottom.

You may edit the text directly in the "Edit Text" tab, or type or paste your own Markdown. Click "Preview Document" to see what the finished document will look like. Click "Download PDF" to save the document as a PDF file. In Chrome or Edge, "Download PDF" and "Download Markdown" open a "Save As" window so you can choose the folder, and it remembers the last folder used ("Open Markdown" also starts there); other browsers save to the Downloads folder. You may also click "Copy to Clipboard" to paste the text elsewhere.

Click "Download Markdown" (Ctrl+S) to save an editable copy of the document as a .md file. Later, click "Open Markdown" (Ctrl+O) and choose that file to load it again: the document is placed in the text area and the form above is filled back in to match it, so you can make changes and generate an updated document. Checklist items that are not on the form (for example, ones typed by hand) stay in the document text but are not checked on the form; you will be told which ones so you can add them to a notes box.

Note: Emoji and a few uncommon symbols are left out of the PDF. Pictures only appear in the PDF if they are embedded in the text; a picture linked to a file on the computer shows as "[Image: description]."

## CSV Formatter
This tool turns a CSV list of names into lines of text that can be pasted directly into the source code of other programs. "Illness Tracker" format creates lines like `'Lastname, Firstname',` for the teacher list in the Illness Tracker. "ePass" format creates lines like `{ name: "Lastname, Firstname", email: "email@example.com" },`.

### Usage
Open the file in your browser. Choose the format and select a CSV file with each person's last name, first name, and email (email is only needed for ePass). If the CSV has a header row (such as "Last Name, First Name, Email"), it is recognized and skipped, and the columns may be in any order. Without a header row, the columns must be in the order last name, first name, email. Names with apostrophes, like O'Brien, are handled automatically. Click "Copy to Clipboard" and paste the lines into the program's source code.

## CSV Converter
This tool converts a class roster CSV into the files needed after a CPR or Stop the Bleed class. "ARC-CPR" creates a file for uploading to the American Red Cross with each selected student marked "Successful." "STB" creates a file for the STB Emailer.

### Usage
Open the file in your browser and choose a CSV file with the columns "First Name," "Last Name," "Email," and "Site." The columns may be in any order, and similar names such as "School" or "Email Address" also work. The program shows how many students were loaded and marks anyone missing a name or email with ⚠. All students are selected by default; uncheck anyone who should not be included. Choose the output format and click "Download CSV." In Chrome or Edge a "Save As" window opens so you can choose the folder, and it remembers the last folder used for each format; other browsers save to the Downloads folder. The file is named `CPR-YYYYMMDD.csv` or `STB-YYYYMMDD.csv`.

## License
Copyright (C) 2026 Bob Frederick.

srn-apps is free software, released under the GNU General Public License, version 2 or (at your option) any later version (`GPL-2.0-or-later`). The full license text is in [`COPYING`](COPYING).

Two applications include small third-party libraries under the MIT License: `contacts.html` (qrcode-generator) and `student-support-strategies.html` (marked). [`LICENSES.md`](LICENSES.md) lists the license of every application and the full text of each third-party license.

These tools are provided without any warranty.
