## Easy to download and install

The latest version can be downloaded here: **[https://github.com/fuyuncat/rquery/releases](https://github.com/fuyuncat/rquery/releases)**<br/>

We have compiled rpm packages and executable files for three platforms by default, CentOS7/CentOS8/MacOS. You can use method 1 & 2 to install the rpm package or extract the executable file directly on these platform. And you can also compile the source code (g++ 11 required) on any other platform.

* Install method 1<br/>
   download the rpm file<br/>
   sudo rpm -Uhv <downloaded_rpm_file><br/>

* Install method 2<br/>
   download the compiled zip file<br/>
   unzip the zip file<br/>
   chmod ugo+x rq<br/>
   cp rq /usr/bin/<br/>
   or <br/>
   directly run it from local.<br/>

* Install method 3 (g++ 11 required)<br/>
   Download source code zip<br/>
   Unzip the downloaded file<br/>
   sudo yum -y install boost-devel<br/>
   make<br/>
   make install<br/>
<br/>
