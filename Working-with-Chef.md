# How does Chef works ?

Refer -  [https://docs.chef.io/chef_overview.html](https://docs.chef.io/chef_overview.html)

# Lab - Setting up Workstation for Chef lab

* We are going to use [https:/learn.chef.io](https:/learn.chef.io) as a source of information for various examples. 
* We will setup Chef DK on the ec2 server. 
* For detailed  instructions please visit - [https://docs.chef.io/install_dk.html](https://docs.chef.io/install_dk.html) and from this page you can visit 
[https://downloads.chef.io/chefdk](https://downloads.chef.io/chefdk)
for downloading the respective installable. 

* Download appropriate version from [https://downloads.chef.io/chefdk](https://downloads.chef.io/chefdk)

-- download chef DK
1. `wget  https://packages.chef.io/files/stable/chefdk/2.5.3/el/7/chefdk-2.5.3-1.el7.x86_64.rpm`

[If you are lost refer - refer instructions for instructions http://www.thegeekstuff.com/2016/03/chef-workstation-install-linux/]

2. Run the installable 

--replace rpm filename with correct file so as to install chefdk

`sudo rpm -ivh chefdk-0.11.2-1.el7.x86_64.rpm `

3. Verify the installation by typing 

`chef verify`
 
4. Verify Chef DK version

If it is installed correctly you should see the chef version.

`chef --version`

5. Install tree 

`sudo yum install tree`

6. Install git

`sudo yum install git`


# Lab - Configure Resource

We will be running the commands provided at link on ec2 server. 

Note the following features such as 
* Creating a file 
* NOT CREATING  A FILE IF IT ALREADY EXISTS (Configuration is ensured)
* UPDATING the content outside
* Ensuring that Chef maintains the content
[https://learn.chef.io/modules/learn-the-basics/rhel/aws/configure-a-resource#/](https://learn.chef.io/modules/learn-the-basics/rhel/aws/configure-a-resource#/)

After we understood the Chef basic concept we will understand how to use ‘package’  and ‘service’ resource.

# Lab - Configure Package and Service

[https://learn.chef.io/modules/learn-the-basics/rhel/aws/configure-a-package-and-service#/](https://learn.chef.io/modules/learn-the-basics/rhel/aws/configure-a-package-and-service#/)

We need to note following points.

Order of execution 

After this lab we will move to Cookbook lab.

# Lab - Using Cookbook
We will be following instructions provided at 
[ https://learn.chef.io/modules/learn-the-basics/rhel/aws/make-your-recipe-more-manageable#/]( https://learn.chef.io/modules/learn-the-basics/rhel/aws/make-your-recipe-more-manageable#/)

We need to note following items.

Cookbooks 
Test and Repair Approach
Recipe run list

Having understood this we will now move to what AWS Offers in addition to Chef support.


