This is a wiki for hpms, the Homepass Mac Switcher (give me a break).  I am going to copy/paste this from the README.txt file, because most of you cannot survive if a wiki page doesn't exist.  That is what this page (and I) are here for.

This is going to be very basic.  First off:

### _**THIS IS ONLY FOR DD-WRT BASED ROUTERS**_

If you are not using a DD-WRT router, you should not use this script.  Period.
End of story.  You could mess things up.  The author, GBATEMP, its
parent company, subsidiaries, grandma, other relatives, my cats, or anyone
associated in the creation of this script will not be responsible for any lost,
damaged, or destroyed equipment, self-respect, or sanity if you do not
heed this warning.  I warned you.  Keep in mind that this is a beta script.  I
will do my best to work on it.  You use this at your own risk.

Anyway, there are two versions of this script, hpms_atheros.sh and hpms_broadcom.sh.
Use the one that your router is based on.  You can find out what hardware your
router uses by going to your router's main page (usually by typing 192.168.1.1
into a browser of your choice) and navigating to Status -> Router.  Under the
section title "CPU" you should see the "CPU Model" that your router uses.  If it
does not say "Atheros XXX" or "Broadcom XXX" (where XXX is anything that follows)
these scripts may not work for you.  These scripts also assume that "/dev/urandom"
exists on your hardware.  It would be unlikely that it does not, but keep this
in mind.

**-------------------------------INSTRUCTIONS-------------------------------------**

1.Figure out what hardware your router uses.  To this, go to your router's main
page (usually 192.168.1.1 in your favorite browser).  Then, navigate to
Setup -> Router.  Look for the section labeled "CPU".  Under this section, look
for "CPU Model".  If it does not say "Atheros" or "Broadcom", STOP HERE, YOU ARE
DONE!!!  If you do not heed this warning, proceed at your own risk.

2.Telnet/SSH into your router by typing into a terminal program/application:

                 Telnet
                 [user@foo ~]$ telnet [router ip address] {ENTER}
                 ddwrt login: root {ENTER}
                 Password: [password for admin account] {ENTER}
           
                 SSH
                 [user@foo ~]$ ssh [router ip address] -l root {ENTER}
                 password: [password for admin account] {ENTER}

The user name will be "root" and the password will be whatever you set your
password as for the router's admin pages.  In the case of ssh, you may have to
specify the user by using the -l flag (as in the above example).

3.Type this into your terminal session once your are successfully logged in:

      wget -O /tmp/hpms_install http://homepass.chaoticconfused.com/hpms_install/hpms_install_{CPU MODEL}.sh; chmod +x /tmp/hpms_install; /tmp/hpms_install

{CPU MODEL} means either "atheros" or "broadcom", e.g.

`wget -O /tmp/hpms_install http://homepass.chaoticconfused.com/hpms_install/hpms_install_atheros.sh; chmod +x /tmp/hpms_install; /tmp/hpms_install`

4.Leave it alone.  This process could take a few minutes to complete.  Once it
completes, you should start receiving streetpasses.

--------------------------------------------------------------------------------

Currently, the script is setup to use the Prime 16 mac addresses from the spread-
sheet maintained by the GBATEMP forums, which can be found <a href=https://docs.google.com/spreadsheet/ccc?key=0AvvH5W4E2lIwdEFCUkxrM085ZGp0UkZlenp6SkJablE#gid=0">here</a>.

I have each of the current (as of 10/31/2015 at 9:52 PM PST) lists on the server.
For now, I am going to leave it this way.  If this works out, then I will add the
feature to support multiple lists.  Hopefully, I can get some help with that.

------------------------------------Closing-------------------------------------

That's it.  I have nothing more to say.  Test this out if you dare!