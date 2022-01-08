You might get the following error while Angular installation or setup. The resolution is just a step away, Hurray :)

**ERROR:**

_PS C:\Users\<yourName>\angular-project> ng -v_

    ng : File C:\Users\<yourName>\AppData\Roaming\npm\ng.ps1 cannot be loaded because running scripts is disabled on this system. For more information, see about_Execution_Policies at http://go.microsoft.com/fwlink/?LinkID=135170.
    At line:1 char:1
    + ng -v
    + ~~
       + CategoryInfo          : SecurityError: (:) [], PSSecurityException
       + FullyQualifiedErrorId : UnauthorizedAccess


**RESOLUTION:**

Delete the ng.ps1 file from

`C:\Users\<yourName>\AppData\Roaming\npm`

and you should be all set!

