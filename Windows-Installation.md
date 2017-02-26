Requisites:

* Strawberry Perl ([32bit](http://strawberryperl.com/download/5.18.2.2/strawberry-perl-5.18.2.2-32bit.msi)) or ()
* XAMPP
* Luna
* SwiX
* Loader

Hxf4lAM.png

#1 - How to install XAMPP

Open up the XAMPP installer, press Next.
 
8a6da8db459f48429f16f6c0f859c73d.png
 
Make sure those are checked then press next:
NOTE: Uncheck perl so it doesn't make 2 instances of perl on the computer. (Thanks to Lynx for reminding me)
 
28bda50ae0914f36b037f6dc31ada682.png
 
Select the directory you want then press Next.
Congratulations, XAMPP is installed.
Hxf4lAM.png
#2 - How to install Strawberry Perl:
First, open the installer I supplied at the beginning of the post.
Press Next.
 
dac7c8e4d56745c8bbf084fe5c6b8736.png
 
Accept the terms.
 
482fcc2f8faa4e81b0ab1b56cbe51d6e.png
 
Select the directory you want to install Strawberry Perl to.
Press Install.
After it finishes installing, open CMD.
Enter those commands one by one, incase any fails. Ask for help in the comments.
 
cpan Method::Signatures
cpan Digest::MD5
cpan XML::Simple
cpan LWP::Simple
cpan Data::Alias
cpan Cwd
cpan JSON
cpan Coro
cpan DBI
cpan DBD::mysql
cpan Module::Find
cpan List::Util
cpan Math::Round
cpan Switch
cpan File::Fetch
 

Hxf4lAM.png
#3 - How to install Luna on XAMPP:
First, navigate to the XAMPP Directory.
 
16f579b9ebcc44f1935f38c2e848bc22.png
 
Make a folder called Luna and extract the Luna source in there.
 
d890e4cf79a94a0f859ea41a3fff6305.png
 
Navigate to Configuration folder, then open Config.pl in your preferred editor.
Change the dbName from luna to Luna
 
d640891d78aa4b7f9e6a916097022404.png
 
Now, go back to the XAMPP directory and start xampp-control.exe
We have to start Apache and MySQL, but before we do so we need to edit some stuff.
If you have Skype, open it and go to Tools > Options
Navigate to Advanced > Connection
Change it to look like the following:
 
e9d9f668b0b3437b8b864092ecebeb2e.png
 
After doing so, save and restart Skype.
Now, start Apache and MySQL
437c7b9a72034511a846b1b0d473dc49.png
 
If this error shows up:
 
05:12:27 AM  [Apache] 	Port 80 in use by "Unable to open process" with PID 4!
05:12:27 AM  [Apache] 	Apache WILL NOT start without the configured ports free!
05:12:27 AM  [Apache] 	You need to uninstall/disable/reconfigure the blocking application
05:12:27 AM  [Apache] 	or reconfigure Apache and the Control Panel to listen on a different port
Press Win + R, enter "services.msc" without the quotation marks. When it opens, search for "World Wide Web Publishing Service" and stop it. Then try to start apache and mysql again.

7a8cd34e81f141fab3c58f8967eb2182.png

 

Now, open your browser and navigate to http://localhost/phpmyadmin .

Press on import.

 

63f6bcb96e174673acacba4d506c128d.png

 

Navigate to Luna's directory/SQL and select Database.sql, then press "Go". It will automatically create a database called Luna.

Now, open CMD and navigate to Luna's directory, for example:

Luna is located in D:\xampp\luna for me. I will enter the following:

D:
cd xampp
cd luna
NOTE: Don't do the Drive: part (D:) if your XAMPP is installed in system directory (usually C:)

Now, you need to start Luna, enter the following.

perl Run.pm
Now, you need to configure the loader. (Download link at top)

To configure the loader, you need to install SwiX. (Download link at top, too.)

Open the load.swf in SwiX.

Now, double click on 'DoInitAction', you should be in the edit window. Use CTRL + F to search and search for 149.56.111.151, now at this point, replace all the IPs with 127.0.0.1 or localhost (I prefer localhost)
After replacing all IP's, save the SWF to load.swf then move it to your XAMPP's directory/htdocs

Now, navigate to http://localhost/load.swf to play your CPPS!