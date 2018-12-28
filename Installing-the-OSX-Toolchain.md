
To set up the Toolchain on OSX Darwin you need to run the following with **_homebrew_**

    brew install cmake python
    brew install boost --with-python
    brew boost-python3 qt5 gperf git libftdi

Next you need to edit QT5_PREFIX in [summon-fpga-tools.sh](https://github.com/esden/WTFpga/blob/master/summon-fpga-tools.sh#L201) (line 201) and put in the full path to qt5 _(/usr/local/Cellar/qt5/<version>)_

    QT5_PREFIX=/usr/local/Cellar/qt/5.11.2
