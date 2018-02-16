# How To Install A Certificate In Google Chrome
* Get the root\_ca certificate (default path is /etc/pki/elk/certs/server\_root.pem) and put it somewhere on your machine
* Open up Google Chrome and click the menu button in the top right hand corner
* Click 'Settings'

[[/images/1.JPG|Step 1]]

* Scroll down to the bottom. Expand the advanced setting and click on 'Manage Certificates'

[[/images/2.JPG|Step 2]]

* At the top of the new windows that opens up, click on 'Trusted Root Certification Authorities'
* Below the box that contains the list of certificates, click 'Import'

[[/images/3.JPG|Step 3]]

* Other than clicking all the buttons that say 'next', 'accept', and 'yes', you only have to 
click the button that says 'Browse' to find and install your certificate

[[/images/4.JPG|Step 4]]

* On Microsoft Windows, another window will pop up asking if you're absolutely positive that you
want to have this root certificate on your machine. You're pretty positive, right? Click 'Yes'

[[/images/5.JPG|Step 5]]

* Close Google Chrome and reopen it. Navigate to a website that uses a certificate that is a 
child of the root certificate you just installed

TODO THROW AN EXAMPLE IN HERE FOR A WEBSITE TO NAVIGATE TO