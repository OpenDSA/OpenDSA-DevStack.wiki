Generate canvas course using OpenDSA-LTI web interface.
============================================


1. If you don't have OpenDSA-DevStack installed, follow the instructions [here](https://github.com/OpenDSA/OpenDSA-DevStack/blob/master/README.md) for setup. If you already have it installed, follow the instructions [here](https://github.com/OpenDSA/OpenDSA-DevStack/blob/master/README.md#keep-opendsa-lti-up-to-date) to get it up to date.
2. Login to the application with admin account (admin@codeworkout.org, pass: adminadmin).
3. Click `Upload Books` in the navigation bar, then select [test_CS3.json](https://github.com/OpenDSA/OpenDSA-LTI/blob/RailsConfigIntg/test_CS3.json) file under OpenDSA-LTI folder and hit `Submit File`.
4- Go to hhtps://www.canvas.instructure.com and create a course and give it "OpenDSA-LTI" name. Copy the course ID from the URL, you will use it later.
5-  Go to admin area and link the course offering to canvas instance 
6- Add canvas course ID and code as shown below
7- Go to Inst Book page to link the book you have just uploaded to the course offering
- Go to LMS access to give instructor access to the canvas instance
- log out and log in using instructor account and update your access token through lms access view. follow the instruction here to get canvas access token
- Go to the course offering view and compile the book
- At this point the book is generated in canvas and linked to the compiled book on the server file system.
since we don't have the book compilation step automated yet, you should compile the book manually.
I've updated the make file for CS3 book to compile it in the right folder. So you need to do the following

cs /vagrant/OpenDSA-DevStack/OpenDSA
make CS3