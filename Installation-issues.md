### Installation issues
I really recommend you install this in a virtual env, as you will install specific versions of some packages which might conflict on what you have. If not, you can just install it normally.
If you have installed the packages manually, you might have errors such as the following:
----
ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.

- Problem: PIP is pulling a cached copy in your installtion.
- Solution: Ignore cached copy of the installation and download again. Just replace **tensorflow-cpu** with the package you want to install.
>pip install tensorflow-cpu --no-cache-dir
----
ERROR: **Can't find model 'en_core_web_sm'**
```
File "C:\Users\User\Desktop\botssplayground\khepri.discord2\env\lib\site-packages\spacy\util.py", line 175, in load_model
    raise IOError(Errors.E050.format(name=name))
OSError: [E050] Can't find model 'en_core_web_sm'. It doesn't seem to be a shortcut link, a Python package or a valid path to a data directory.
```
- Problem: You likely forgot load the EN model properly.
- Solution: Execute the code below first, and run the program again.
>python -m spacy download en_core_web_sm
----
ERROR:
```
"C:\Users\User\Desktop\botssplayground\khepri.discord\env\lib\site-packages\keras\engine\saving.py", line 1004, in load_weights_from_hdf5_group
    original_keras_version = f.attrs['keras_version'].decode('utf8')
AttributeError: 'str' object has no attribute 'decode'
```
- Problem: tensorflow-cpu 2.3.1 requires h5py<2.11.0,>=2.10.0, but you'll have h5py 3.1.0 which is incompatible.
- Solution: Uninstall h5py and install a compatible version.
>pip install h5py==2.10.0
----