#*************************************************************************
# Copyright (c) 2020 ITER Organization.
# EPICS BASE is distributed subject to a Software License Agreement found
# in the file LICENSE that is included with this distribution.
#*************************************************************************
TOP = ../..

include $(TOP)/configure/CONFIG

TARGETS += $(COMMON_DIR)/example314Test.dbd
example314Test_DBD += example314.dbd

PROD_LIBS += example314Support
ifneq ($(SNCSEQ),)
    PROD_LIBS += seq pv
endif
PROD_LIBS += $(EPICS_BASE_IOC_LIBS)

TESTPROD_HOST += example314Test
example314Test_SRCS += example314Test.c
example314Test_SRCS += example314Test_registerRecordDeviceDriver.cpp
TESTS += example314Test

TESTSCRIPTS_HOST += $(TESTS:%=%.t)

include $(TOP)/configure/RULES
