= SNS ADARA SYSTEM =

This wiki site describes the system architecture for the next-generation Data Aquisition System (DAS) at the [http://www.sns.gov/ Spallation Neutron Source (SNS)] at [http://www.ornl.gov/ Oak Ridge National Laboratory (ORNL)] -- "ADARA".

ADARA stands for "Accelerating Data Acquisition, Reduction, and Analysis" and is a collaborative project between the [http://www.sns.gov/ SNS] and [http://www.ornl.gov/ ORNL's] [http://computing.ornl.gov/ Computing and Computational Sciences Directorate (CCSD)] to develop "next-generation" software and hardware components for [http://www.sns.gov/ SNS] data acquisition.
The goal of ADARA is to provide real time (streaming) data acquisition and data analysis system(s) for [http://www.sns.gov/ SNS] that will ultimately provide the researchers using the [http://www.sns.gov/ SNS] beam lines with effectively instant access to their reduced experimental data both during, and after, data collection.

[[Image(ADARA.Overview.Figure.thumb.png, link=https://trac.sns.gov/adara/attachment/wiki/WikiStart/ADARA.Overview.Figure.jpg)]]

The main ADARA software infrastructure contains the following key software components:
* [https://trac.sns.gov/adara/wiki#StreamManagementServiceSMS '''Stream Management Service (SMS)'''] for collecting and collating neutron pulse and event data from detector system preprocessors, as well as Process Variables (PVs) from the beamline Slow Controls and Sample Environment subsystems, and producing a hybrid streaming network protocol that combines these data along with run-time experiment/run meta-data;
* [https://trac.sns.gov/adara/wiki#StreamingTranslationServiceSTS '''Streaming Translation Service (STS)'''] receives the live data stream from the SMS and applies it to produce live [http://www.nexusformat.org/ NeXus] Event files, available immediately upon completion of a given experimental run, for reduction and analysis;
* [https://trac.sns.gov/adara/wiki#PVStreamerSlowControlsandSampleEnvironment '''"PVStreamer"'''] service collects the values and status of Slow Controls and Sample Environment Process Variables (PVs) and delivers them to the SMS for inclusion in the hybrid network protocol stream;
* [https://trac.sns.gov/adara/wiki#Post-ProcessingandReduction '''Post-Processing and Reduction'''] service is notified when the STS completes the generation of the [http://www.nexusformat.org/ NeXus] Event file, and proceeds to apply pre-defined data post-processing and reduction operations, customizable on a per-beamline basis, and then archives and catalogs the resulting data files.

There is also an [https://trac.sns.gov/adara/wiki#ADARATestHarness ADARA Test Harness] for building and testing various ADARA software components, using historical SNS experiment data. This Test Harness can be used for Manual Testing as well as regular Integration Testing via the Jenkins Test and Build system.