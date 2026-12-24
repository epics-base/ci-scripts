TOP=../..

include $(TOP)/configure/CONFIG
#----------------------------------------
#  ADD MACRO DEFINITIONS BELOW HERE

# xxxRecord.h will be created from xxxRecord.dbd
DBDINC += xxxRecord

# Install xxxSupport.dbd into <top>/dbd
DBD += xxxSupport.dbd

# Build an IOC support library
LIBRARY_IOC += example314Support

# Compile and add the code to the support library
example314Support_SRCS += xxxRecord.c
example314Support_SRCS += devXxxSoft.c

# Link locally-provided code into the support library,
# rather than directly into the IOC application.
# This is required for Windows DLL builds.
example314Support_SRCS += dbSubExample.c
example314Support_SRCS += example314Hello.c
example314Support_SRCS += initTrace.c

example314Support_LIBS += $(EPICS_BASE_IOC_LIBS)


# Build the IOC application
PROD_IOC = example314

# example314.dbd will be created and installed
DBD += example314.dbd

# example314.dbd will include these files:
example314_DBD += base.dbd
example314_DBD += xxxSupport.dbd
example314_DBD += dbSubExample.dbd
example314_DBD += example314Hello.dbd
example314_DBD += initTrace.dbd

# example314_registerRecordDeviceDriver.cpp derives from example314.dbd
example314_SRCS += example314_registerRecordDeviceDriver.cpp

# Build the main IOC entry point where needed
example314_SRCS_DEFAULT += example314Main.cpp
example314_SRCS_vxWorks += -nil-

# Link in the code from our support library
example314_LIBS += example314Support

# To build SNL programs, SNCSEQ must be defined
# in the <top>/configure/RELEASE file
ifneq ($(SNCSEQ),)
    # Build sncExample into example314Support
    sncExample_SNCFLAGS += +r
    example314_DBD += sncExample.dbd
    # A .stt sequence program is *not* pre-processed:
    example314Support_SRCS += sncExample.stt
    example314Support_LIBS += seq pv
    example314_LIBS += seq pv

    # Build sncProgram as a standalone program
    PROD_HOST += sncProgram
    sncProgram_SNCFLAGS += +m
    # A .st sequence program *is* pre-processed:
    sncProgram_SRCS += sncProgram.st
    sncProgram_LIBS += seq pv
    sncProgram_LIBS += $(EPICS_BASE_HOST_LIBS)
endif

# Finally link IOC to the EPICS Base libraries
example314_LIBS += $(EPICS_BASE_IOC_LIBS)

include $(TOP)/configure/RULES
#----------------------------------------
#  ADD EXTRA GNUMAKE RULES BELOW HERE

