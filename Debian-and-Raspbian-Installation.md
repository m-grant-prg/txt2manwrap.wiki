There is a choice of two repositories for Debian and Raspbian installation; OpenSUSE Build Service (OBS) and Bintray.
OBS will provide packages for all supported versions of Debian and Raspbian.
Bintray will contain packages for the latest stable version of Debian and Raspbian. The reason for this difference is that packages in this repo are manually built as opposed to being built by a build farm.

# Installing from the OpenSUSE Build Service Repository
* Please follow the the following link

	https://software.opensuse.org//download.html?project=home%3Am-grant-prg&package=txt2manwrap
* Select 'Debian'
* Select 'Add repository and install manually'
* Follow the instructions given choosing between Debian and Raspbian.

# Installing from the Bintray Repository
To add this repository to your system please type the following:-
* sudo apt-get install software-properties-common apt-transport-https
* For Debian:- sudo add-apt-repository 'deb https://dl.bintray.com/mgrantprg/debian-utils buster stable'
* For Raspbian:- sudo add-apt-repository 'deb https://dl.bintray.com/mgrantprg/raspbian-utils buster stable'
* wget -qO - https://bintray.com/user/downloadSubjectPublicKey?username=mgrantprg | sudo apt-key add -
* sudo apt-get update

To install this script on your system for use please type the following:-
* sudo apt-get update
* sudo apt-get install txt2manwrap

To uninstall this package at any time please type:-
* sudo apt-get remove txt2manwrap
