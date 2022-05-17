
Platform Architecture | OpenStudio SDK Version | Python Versions | https://test.pypi.org/ | https://pypi.org/
-- | -- | -- | -- | --
win_amd64 | 3.4.0 | cp37,cp38, cp39,cp310 | available | available
linux_x86_64 | 3.4.0 | py3 | available | available
macos_x86_64 | 3.4.0 | py3 | available | available
macosx_11_0_arm64 | 3.4.0 | py3 | available | no
win_amd64 | 3.3.0 | cp37,cp38, cp39 | available | available
linux_x86_64 | 3.3.0 | py3 | available | available
macos_x86_64 | 3.3.0 | py3 | available | available
win_amd64 | 3.2.0 | cp37,cp38, cp39 | available | available
linux_x86_64 | 3.2.0 | py3 | available | available
macos_x86_64 | 3.2.0 | py3 | available | available

Links to the openstudio project:

* [PyPi](https://pypi.org/project/openstudio/)
    * Builds are released on PyPi for each official release
* [TestPyPi](https://test.pypi.org/project/openstudio/)
    * Builds are released Daily / per Pull Request
    * Releases are subject to deletion without any prior notice

To install the latest official distribution: `pip install openstudio`

To install a former official distribution: `pip install openstudio==3.3.0`

To install a specific distribution from testpypi: `pip install -i https://test.pypi.org/simple/ openstudio==3.4.0rc2`

