# Fixing Proton VPN failing to launch on Kali Linux: FIDO2 `public_suffix_list.dat`

**Date:** December 27, 2026  
**Distribution:** Kali Linux  
**Python:** 3.14 (as shown in the traceback)  
**Proton VPN:** `linux-vpn-gui@7.0.0+x86-64` / `proton-vpn-gtk-app==4.22.0`

## Overview

After running an `apt upgrade` and making some other system changes, Proton VPN stopped launching on my Kali Linux machine. Clicking the desktop icon appeared to start the application, but it exited before displaying the GUI.

Proton VPN support was unable to assist because Kali Linux is not officially supported. I investigated the issue locally and traced it to a broken symbolic link in the Python `fido2` package.

## 1. Reproduce the error

Launch Proton VPN directly from a terminal rather than through the desktop icon:

```bash
protonvpn-app
```

The application produced the following relevant exception:

```text
FileNotFoundError: [Errno 2] No such file or directory: '/usr/lib/python3/dist-packages/fido2/public_suffix_list.dat'
```

<details>
<summary>Full original traceback and startup output</summary>

```text
$ protonvpn-app
2026-12-27T15:34:00.875211+00:00 | proton.vpn.app.gtk.translator:48 | INFO | Using catalog None for {'LANG': 'en_US.UTF-8'}.
2026-12-27T15:34:00.875439+00:00 | proton.vpn.app.gtk.translator:67 | INFO | Localization enabled: False.
2026-12-27T15:34:00.944268+00:00 | proton.vpn.core.session_holder:78 | INFO | app version: linux-vpn-gui@7.0.0+x86-64
Traceback (most recent call last):
  File "/usr/bin/protonvpn-app", line 33, in <module>
    sys.exit(load_entry_point('proton-vpn-gtk-app==4.22.0', 'console_scripts', 'protonvpn-app')())
             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
  File "/usr/lib/python3/dist-packages/proton/vpn/app/gtk/__main__.py", line 34, in main
    controller = Controller.get(executor, exception_handler)
  File "/usr/lib/python3/dist-packages/proton/vpn/app/gtk/controller.py", line 81, in get
    executor.submit(controller.initialize_vpn_connector).result()
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
  File "/usr/lib/python3.14/concurrent/futures/_base.py", line 454, in result
    return self.__get_result()
           ~~~~~~~~~~~~~~~~~^^
  File "/usr/lib/python3.14/concurrent/futures/_base.py", line 396, in __get_result
    raise self._exception
  File "/usr/lib/python3/dist-packages/proton/vpn/app/gtk/controller.py", line 121, in initialize_vpn_connector
    self._connector = await self._api.get_vpn_connector()
                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3/dist-packages/proton/vpn/core/api.py", line 146, in get_vpn_connector
    await self.load_settings()
  File "/usr/lib/python3/dist-packages/proton/vpn/core/api.py", line 178, in load_settings
    user_tier = self._session_holder.user_tier or 0
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3/dist-packages/proton/vpn/core/session_holder.py", line 116, in user_tier
    if self.session.loaded:
       ^^^^^^^^^^^^
  File "/usr/lib/python3/dist-packages/proton/vpn/core/session_holder.py", line 107, in session
    self._session = self._proton_sso.get_default_session(
                    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^
        override_class=partial(VPNSession, locale=self._locale, timezone=self._timezone)
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    )
    ^
  File "/usr/lib/python3/dist-packages/proton/sso/sso.py", line 201, in get_default_session
    return self.get_session(account_name, override_class)
           ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3/dist-packages/proton/sso/sso.py", line 170, in get_session
    session = override_class(self._appversion, self._user_agent)
  File "/usr/lib/python3/dist-packages/proton/vpn/session/session.py", line 152, in __init__
    from proton.vpn.session.u2f import U2FKeys
  File "/usr/lib/python3/dist-packages/proton/vpn/session/u2f.py", line 25, in <module>
    from proton.vpn.session import fido2_handler
  File "/usr/lib/python3/dist-packages/proton/vpn/session/fido2_handler.py", line 24, in <module>
    from proton.vpn.session.fido2_2 import (create_client,  # noqa: F401
                                            create_options,
                                            create_from_client_assertion)
  File "/usr/lib/python3/dist-packages/proton/vpn/session/fido2_2.py", line 23, in <module>
    from fido2.client import (Fido2Client, DefaultClientDataCollector,
                              UserInteraction as Fido2UserInteraction,
                              AssertionSelection)
  File "/usr/lib/python3/dist-packages/fido2/client/__init__.py", line 50, in <module>
    from ..rpid import verify_rp_id
  File "/usr/lib/python3/dist-packages/fido2/rpid.py", line 44, in <module>
    with open(tld_fname, "rb") as f:
         ~~~~^^^^^^^^^^^^^^^^^
FileNotFoundError: [Errno 2] No such file or directory: '/usr/lib/python3/dist-packages/fido2/public_suffix_list.dat'
```

</details>

## 2. Identify the cause

Navigate to the directory referenced in the exception and inspect its contents:

```bash
cd /usr/lib/python3/dist-packages/fido2
ls -l
```

The relevant entry was:

```text
lrwxrwxrwx 1 root root    53 Dec 27 10:44 public_suffix_list.dat -> ../../../../share/publicsuffix/public_suffix_list.dat
```

<details>
<summary>Full original directory listing</summary>

```text
└─$ ls -l
total 188
-rw-r--r-- 1 root root 14703 Jul 26 06:02 arkg.py
drwxr-xr-x 3 root root  4096 Dec 27 10:34 attestation
-rw-r--r-- 1 root root  5850 Jul 26 06:02 cbor.py
drwxr-xr-x 3 root root  4096 Dec 27 10:34 client
-rw-r--r-- 1 root root 17276 Jul 26 06:02 cose.py
-rw-r--r-- 1 root root  9182 Jul 26 06:02 ctap1.py
drwxr-xr-x 3 root root  4096 Dec 27 10:34 ctap2
-rw-r--r-- 1 root root  5871 Jul 26 06:02 ctap.py
-rw-r--r-- 1 root root  2873 Jul 26 06:02 features.py
drwxr-xr-x 3 root root  4096 Dec 27 10:34 hid
-rw-r--r-- 1 root root  1371 Jul 26 06:02 __init__.py
-rw-r--r-- 1 root root 18846 Jul 26 06:02 mds3.py
-rw-r--r-- 1 root root  5721 Jul 26 06:02 payment.py
-rw-r--r-- 1 root root  9525 Jul 26 06:02 pcsc.py
lrwxrwxrwx 1 root root    53 Dec 27 10:44 public_suffix_list.dat -> ../../../../share/publicsuffix/public_suffix_list.dat
drwxr-xr-x 2 root root  4096 Dec 27 10:34 __pycache__
-rw-r--r-- 1 root root     0 Jul 26 06:02 py.typed
-rw-r--r-- 1 root root  3891 Jul 26 06:02 rpid.py
-rw-r--r-- 1 root root 15770 Jul 26 06:02 server.py
-rw-r--r-- 1 root root 10440 Jul 26 06:02 utils.py
-rw-r--r-- 1 root root 23219 Jul 26 06:02 webauthn.py
```

</details>

The symbolic link uses a relative path. From `/usr/lib/python3/dist-packages/fido2`, the four `..` components resolve to `/`, meaning the link points to `/share/publicsuffix/public_suffix_list.dat` rather than `/usr/share/publicsuffix/public_suffix_list.dat`.

Relative symbolic links are valid on Linux; the problem in this case is the incorrect relative target, not the use of a relative path itself. The Python package could not open the required data file, causing Proton VPN to terminate during startup.

The exact package or upgrade operation that introduced the broken link was not established.

## 3. Verify the issue before applying the fix

The following additional checks can help confirm that this workaround applies to your system:

```bash
cd /usr/lib/python3/dist-packages/fido2
ls -l public_suffix_list.dat
readlink public_suffix_list.dat
ls -l /usr/share/publicsuffix/public_suffix_list.dat
```

Only proceed if the existing entry is a symbolic link, its target is broken, and the intended file exists and is readable at `/usr/share/publicsuffix/public_suffix_list.dat`. If the intended file is missing, investigate the package providing it instead of creating another broken link.

## 4. Repair the symbolic link

From the FIDO2 package directory, remove the broken symbolic link and recreate it using an absolute path:

```bash
cd /usr/lib/python3/dist-packages/fido2
sudo rm public_suffix_list.dat
sudo ln -s /usr/share/publicsuffix/public_suffix_list.dat .
```

Confirm that the new link resolves correctly:

```bash
ls -l public_suffix_list.dat
readlink -e public_suffix_list.dat
```

Expected resolved path:

```text
/usr/share/publicsuffix/public_suffix_list.dat
```

## 5. Relaunch Proton VPN

Launch the application from the desktop icon or run:

```bash
protonvpn-app
```

**Observed result:** Proton VPN successfully launched from the desktop icon after the symbolic link was repaired. No application reinstall was necessary for this fix.

## Notes

- This is a locally verified workaround for the specific startup error above, not an official Proton VPN fix or a general solution for every launch failure.
- The repair modifies a system Python package directory. A future package upgrade or reinstall may overwrite the link.
- Successful GUI startup was confirmed. 
- Confirmed VPN routing with terminal command `curl -s icanhazip.com`. This returned the VPN routed IP, not my ISP provided IP.

## Conclusion

Launching a failing graphical application directly from the terminal can reveal exceptions that are not obvious in the usual logs. In this case, the Python traceback led directly to a broken dependency link, and correcting that link restored application startup.
