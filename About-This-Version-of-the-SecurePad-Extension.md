SecurePad is an encryption plugin for Notepad++, which uses Bruce Schneier's implementation of the Blowfish cipher - this accompanies Schneier's Applied Cryptography.


## Bug Fix
I have identified a problem in lines 403 to 420 of the original PluginDefinition.cpp, where the ECB parameter was passed. This caused the plugin to apply Blowfish encryption in ECB mode, which would make it easier to derive the original plaintext from the encrypted content. I have forked the original repo and modified the code to use Cipher Feedback (CFB) mode instead.


## Important
The DLL included is a copy of the original. The project must therefore be recompiled to get a plugin containing the bug fix.