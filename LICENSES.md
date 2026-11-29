# Licenses

This file lists the license of every application in srn-apps and of all third-party code they contain. If anything here seems to conflict with another file, this file and the license texts it points to are what apply.

## Summary

| File | What it is | Original code | Third-party code inside it |
|---|---|---|---|
| `accommodations.html` | Student Accommodation Email Generator | GPL-2.0-or-later | None |
| `bulk-emailer.html` | Bulk Emailer | GPL-2.0-or-later | None |
| `contacts.html` | Contacts | GPL-2.0-or-later | qrcode-generator (MIT) |
| `csv-converter.html` | CSV Converter | GPL-2.0-or-later | None |
| `csv-formatter.html` | CSV Formatter | GPL-2.0-or-later | None |
| `health_info_form.html` | Health Information Form | GPL-2.0-or-later | None |
| `illness-tracker.html` | Classroom Illness Tracker | GPL-2.0-or-later | None |
| `student-support-strategies.html` | Student Support Strategies | GPL-2.0-or-later | marked (MIT; its license file also carries the Markdown BSD-style notice) |
| `README.md`, `accommodations-readme.txt`, `health_info-readme.txt`, `LICENSES.md` | Documentation | GPL-2.0-or-later | None |

`contacts.js` is not part of this project. It is a data file you create with `contacts.html`, it holds your own contact details, and it is listed in `.gitignore` so it is never committed.

## Project license: GNU GPL version 2 or later

Copyright (C) 2026 Bob Frederick
Documentation contributions by Ryan Frederick.

The srn-apps applications and documentation are free software: you can redistribute them and/or modify them under the terms of the GNU General Public License as published by the Free Software Foundation, either version 2 of the License, or (at your option) any later version.

They are distributed in the hope that they will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

The full text of the GNU General Public License version 2 is in [`COPYING`](COPYING). SPDX identifier: `GPL-2.0-or-later`.

Each application is a single HTML file, and that file is its complete source code. Anyone who passes on a copy, changed or not, must keep these notices and pass it on under the same license.

## Third-party code

The libraries below are copied into the HTML files so the applications work offline. They keep their own licenses, which are listed in full below. The MIT and BSD-style licenses allow this code to be included in a GPL project, but the GPL does not replace them: this code may still be used under its original license, separately from srn-apps. The start and end of each library are marked with comments in the file.

### qrcode-generator

- **Used in:** `contacts.html` (the block headed "QR Code Generator", ending before the "App Code" block)
- **Author:** Kazuhiko Arase
- **Source:** https://github.com/kazuhikoarase/qrcode-generator
- **License:** MIT (SPDX: `MIT`)

```
MIT License

Copyright (c) 2009 Kazuhiko Arase

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### marked v15.0.12

- **Used in:** `student-support-strategies.html` (the block headed "MARKDOWN LIBRARY", ending before the "JAVASCRIPT" block)
- **Authors:** MarkedJS and Christopher Jeffrey
- **Source:** https://github.com/markedjs/marked
- **License:** MIT (SPDX: `MIT`). marked's license file also contains John Gruber's Markdown license, reproduced here as it appears there.

The text below is marked's `LICENSE.md` as published with version 15.0.12:

```
# License information

## Contribution License Agreement

If you contribute code to this project, you are implicitly allowing your code
to be distributed under the MIT license. You are also implicitly verifying that
all code is your original work. `</legalese>`

## Marked

Copyright (c) 2018+, MarkedJS (https://github.com/markedjs/)
Copyright (c) 2011-2018, Christopher Jeffrey (https://github.com/chjj/)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

## Markdown

Copyright © 2004, John Gruber
http://daringfireball.net/
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
* Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
* Neither the name “Markdown” nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

This software is provided by the copyright holders and contributors “as is” and any express or implied warranties, including, but not limited to, the implied warranties of merchantability and fitness for a particular purpose are disclaimed. In no event shall the copyright owner or contributors be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including, but not limited to, procurement of substitute goods or services; loss of use, data, or profits; or business interruption) however caused and on any theory of liability, whether in contract, strict liability, or tort (including negligence or otherwise) arising in any way out of the use of this software, even if advised of the possibility of such damage.
```
