1. Install vagrant
3. Using vagrant file create linux-based virtual machine using any modern linux os (latest centos will be ok)

4. Setup the following system on vm:
    * Create git repository
    * Create  java helloworld application.
    * Add source code to repository
    * Create script to install Jenkins and apache httpd  - bash or chef or any other - Jenkins should be installed via script, such that
        * *  Configure Jenkins and Apache for direct access to Jenkins dashboard by HTTP. URL should have form http://1.1.1.1/jenkins where 1.1.1.1 is the ip address of your vm 
        * *  Jenkins should fetch configs from git repository
        * *  Create ant script to compile the code and pack it as jar file
        * *  Setup Jenkins to compile the code - create compilation job
        * *  All scripts and jenkins jobs must be in git repository
        * *  Create "releases" folder on vm instance and configure Apache for direct access to this folder content by HTTP. URL should have form http://1.1.1.1/releases
    Jenkins should place build result (jar) to this folder

Deliverables:
* script for Jenkins+apache+releases folder setup
* git repository with:
  * * java helloworld app
  * * ant script
  * * jenkins configuration

Task is expected to be done in 5 days

Feel free to clarify task details, provide status report, notify if estimated end day will shift via email

Thank you
