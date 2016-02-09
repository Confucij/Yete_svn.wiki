
# Installing required packages

    # yum upgrade
    # yum groupinstall «Development tools»
    # yum install alsa-lib-devel postgresql-devel doxygen gsm-devel mysql-devel speex-devel sqlite-devel cmake rpmdevtools wget php openssl-devel

## Installing IPP

To build yate with IPP codecs module you have to install IPP. Preferred instalation dirrectory is /opt/intel Required IPP version 8.

### Building IPP exaples

Download and extract ipp speech codec samples. 

    $ export IPPROOT=/opt/intel/ipp
    $ cd <extracted_sources>/builder && ./build.sh --sample=speech-codecs --arch=intel64 --ws=make --conf=release --ipp=static --build
    $ mkdir -p  /opt/intel/ipp-speech-codecs/lib
    # cp ../__cmake/speech-codecs.intel64.make.static.release/__lib/release/* /opt/intel/ipp-speech-codecs/lib/
    # cp -r ../sources/ /opt/intel/ipp-speech-codecs/

# Building yate

    $ git clone https://github.com/flamesgroup/yate.git
    $ cd yate
    $ ./autogen.sh && ./configure && make rpm

Now you have all rpm packages in ~/rpmbuild/RPMS
