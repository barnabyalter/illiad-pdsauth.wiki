# Installation from installer## Dependencies
- MSXML 4.0 Service Pack 2 or higher - [http://www.microsoft.com/downloads/details.aspx?familyid=3144b72b-b4f2-46da-b4b6-c5d7485f2b42&displaylang=en](http://www.microsoft.com/downloads/details.aspx?familyid=3144b72b-b4f2-46da-b4b6-c5d7485f2b42&displaylang=en)
##Compile/Install the DLL- Download the installed [PDSAuth Installer.msi](https://github.com/barnabyalter/pdsauth-64/blob/master/pdsauth%20installer/release/pdsauth%20installer.msi?raw=true)- You will be prompted with several windows:![](pics/1.png)

Figure 1 – Click next

---------------------------------------
![](pics/2.png)
Fig 2 - Fill in the fields as shown
- PDS Login URL: https://login.library.nyu.edu/pds?func=load-login&institute=NYU&calling_system=illiad&url=  - PDS Validate URL: http://web1.library.nyu.edu/common/pds_https_wrapper.php?pds_handle=  - ILLiad Application Root URL: http://ill.library.nyu.edu- Access Denied URL: http://library.nyu.edu/errors/ill-library-nyu-edu/access_denied.html 

---------------------------------------
![](pics/3.png)
Fig 2b - Fill in the fields as shown- ILLiad Application Path: /illiad/illiad.dll- PDS Cookie Name: PDS_HANDLE

---------------------------------------
![](pics/4.png)
Fig 2c - Fill in the fields as shown
- Local Cookie Name: nyulibrary_opensso_illiad- Local Cookie Domain: .library.nyu.edu- Local Cookie Path: /

---------------------------------------![](pics/5.png)
Fig 3 - Click next
---------------------------------------
![](pics/6.png)
Fig 4 - Installing
---------------------------------------
![](pics/7.png)

**Note:** You may or may not see an error here, before cancelling see Known Issues below

---------------------------------------

## Install ISAPI filter1.	The above process should install the application on the local computer at _C:/Program Files (x86)/PDSAuth/PDSAuth ISAPI Authentication Filter/PDSAuth.dll_	__32-bit:__ _C:/Program Files/PDSAuth/PDSAuth ISAPI Authentication Filter/PDSAuth.dll_ on 32-bit systems	__Technical Note:__ The application was updated to run on 64-bit systems but is still itself a 32-bit application, so 64-bit systems run it in a compatibility mode.2.	Copy the new _PDSAuth.dll_ file from above into the directory _C:\WINDOWS\SysWOW64\inetsrv_.	__32-bit:__ _C:\WINDOWS\system32\inetsrv_ on 32-bit systems	__Technical Note:__ WOW64 denotes Windows on Windows 64-bit. On 64-bit Windows, 32-bit applications are the exception, so even though system32 denotes 32-bit, it is the standard folder and is hence used for 64-bit applications on 64-bit Windows. The same is true for Program Files (x86), which denotes a 32-bit architecture explicitly.3.	Open IIS Manager and under "Default Web Site" browse to the "ISAPI Filters" and add a new filter called "PDSAuth" pointing to the location at _C:\WINDOWS\SysWOW64\inetsrv\PDSAuth.dll_ (or _C:\WINDOWS\system32\inetsrv\PDSAuth.dll_  depending on your architecture)4. Enable the ISAPI filter by opening "ISAPI and CGI Restrictions" and adding "PDSAuth" with the appropriate DLL path.5. Set application pool identity for DefaultAppPool and ILLiad to an identity that has access to execute the dll. In our case that is a change from ApplicationPoolIdentity to NetworkService6. Make sure that "Enable 32-bit applications" is set to true for all relevant application pools7. Recycle affected application pools and restart IIS and the filter should be activated.	__IIS Troubleshooting Note:__ Browse back to the ISAPI Filters management page: In IIS 6.0 make sure the filter has an upwards pointing green arrow. If there is a downwards pointing red arrow, check below for troubleshooting; In IIS 7.5 check the EventLog to see if there is an Application Error for PDSAuth.## Edit the Registry1.	Go to Start>Run and type in regedit2.	Go to File>Import in the Registry Editor menu3.	Choose the file _PatronStatuses.reg_, which you can [download here](https://raw.githubusercontent.com/barnabyalter/pdsauth-64/master/pdsauth%20installer/patronstatuses.reg)4.	This creates the of valid patron statuses, it just creates examples and actually needs to be updated with real status values5.	Restart IIS after editing the Registry## Redirect root to applicationAfter the ISAPI filter is setup on the illiad.dll you want to make sure that all ILLiad login requests redirect to the illiad.dll
1.	In the Website root folder (/inetpub/wwwroot) create a file called index.htm redirecting to the illiad.dll.2.	In the ILLiad root folder (/inetpub/wwwroot/illiad) create a file called index.htm redirecting to the illiad.dll.3.	Backup the file /inetpub/wwwroot/illiad/Logon.html and edit the file to redirect to the illiad.dll.4.	The following source code can be used to create a meta tag redirect with a JavaScript backup.		<html> <head> <meta http-equiv="refresh" content="0;url=http://ill.library.nyu.edu/illiad/illiad.dll"> <script type="text/javascript"> <!-- window.location = "http://ill.library.nyu.edu/illiad/illiad.dll" //--> </script>  </head> <body> <noscript> If you are not automatically redirected, <a href="http://ill.library.nyu.edu/illiad/illiad.dll">click here</a>. </noscript> </body> </html> Since this runs on an IIS server you could also make a Default.aspx page in these places with a server redirect if you so choose.

## Adding custom status error messages

First you have to enable/install ASP as an IIS component.

Custom errors must be added to the top level and the illiad site level. For the top level, a top-level script should be used. For the illiad site, the error script must live within that site, so at least under /illiad.

In IIS Manager under the custom errors screen the following lines were added to the associated status errors:

	/illiad/error.asp?error=500
	/illiad/error.asp?error=404
	/illiad/error.asp?error=403
