# The Pothos Homebrew tap

This tap hosts Homebrew formulas for Pothos, SoapySDR, and many hardware support modules.

## Dependencies

* XCode command line tools (clang, gcc, g++)
* Install Homebrew: http://brew.sh/

## Add the tap

```
brew tap pothosware/homebrew-pothos
brew update
```

## Install software

```
brew install soapysdr pothos

#install hardware support as needed
brew install soapyremote soapyosmo soapyuhd soapyrtlsdr soapyhackrf soapybladerf
```