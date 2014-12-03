These instructions are from the assumptions of a blank newly installed Mac.

1. First install Xcode and Xquartz ([xquartz.macosforge.org](http://xquartz.macosforge.org)) and then clone the  mantid git repository.

2. Install Apple's Command Line tools (without this then /usr/include will not exist)

         xcode-select --install

2. Install [Homebrew](http://brew.sh):

         ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

3. Add the necessary 'taps'

        brew tap homebrew/science
        brew tap mantidproject/mantid

4. Then install the dependencies (will make a mantid-developer formula soon)

        brew install qt --with-qt3support
        brew install cmake --with-qt
        brew install sip --build-from-source
        brew install pyqt --build-from-source
        brew install qscintilla2
        brew install poco --c++11
        brew install boost --c++11 
        brew install boost-python --c++11
        brew install gsl
        brew install hdf5 --enable-cxx --c++11 --enable-fortran --enable-fortran2003
        brew install libmxml
        brew install muparser
        brew install nexusformat --c++11
        brew install jsoncpp
        brew install oce
        brew install openssl
        brew install qwt5
        brew install qwtplot3d
        brew install google-perftools

5. Now to install the ipython stuff for the terminal in MantidPlot.

        sudo easy_install pip
        sudo pip install sphinx
        sudo pip install ipython
        sudo pip install pygments
        sudo pip install pyzmq

6. Install the theme for sphinx
        
        sudo pip install sphinx_bootstrap_theme

6. Add Homebrew’s site-packages to your python path.

        mkdir -p ~/Library/Python/2.7/lib/python/site-packages
        echo '/usr/local/lib/python2.7/site-packages' > ~/Library/Python/2.7/lib/python/site-packages/homebrew.pth

7. Now you need to patch a header in your python!

        cd /usr/include/python2.7
or

        cd /System/Library/Frameworks/Python.framework/Headers
then

        sudo cp pyport.h pyport.h.original
        sudo patch pyport.h $MANTIDCHECKOUTROOT/Code/Mantid/Build/pyport.patch

   **Note**: If Xcode updates for any reason, the patch will be lost.

8. Then if you want to use the GUI for CMake you will need to install cmake from www.cmake.org

9. Now run CMake and select the Xcode generator with the default native compilers.

10. Now open the project in Xcode (doing this from the command line to ensure the PYTHONPATH is correctly picked up by Xcode).

        cd /path/to/my/build/dir
        open Mantid.xcodeproj

### Troubleshooting ###
1. The main problem that can arise is due to python path issues.  This usually either arises at the CMake or Run from Xcode steps.  It is because the PYTHONPATH is not being picked up.
2. If you have upgraded to Mavericks (OS X 10.9) from a previous version of OS X with homebrew already installed then you may encounter some issues related to the fact that the default std lib has changed.  The easiest way to avoid this is to remove and then re-install all your formulas.
3. You may find that if you build the **MantidPlot** target then you will get errors when you run, such as _Can't start python_ and _Cannot load Curve Fitting Plugins_, this is due to the fact that the MantidPlot target does not contain all the dependencies.  You are best, if you are unsure of the hierarchy, to just use the ALL_BUILD target and then just switch to the MantidPlot target in order to run.