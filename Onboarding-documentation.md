Welcome to the River wiki!

River is an open-source framework that uses AI to guide the fuzz testing of binary programs.

For onboarding on this project, we suggest the following resources:

## Basic information for accessing the Binary Analysis field.
* [Practical Binary Analysis](https://www.pdfdrive.com/practical-binary-analysis-build-your-own-linux-tools-for-binary-instrumentation-analysis-and-disassembly-e158534629.html) by Dennis Andriesse - Great for initial start in the Binary Analysis subject.
* [MOOC course for fuzzing by Code Intelligence](https://academy.code-intelligence.com/p/fuzzing-101) by Code Intelligence
  - The first two parts are very broad, while the third, it is practical, but it assumes some experience with low level developement.
* [Getting started with Dynamic Binary Analysis](https://blog.n0p.me/2018/03/2018-03-27-dynamic-binary-analysis/) - short article

## Basic introduction to fuzzing 
* [The Fuzzing Book](https://www.fuzzingbook.org)
* [IoT Platform Fuzzing:​ Lessons learned](https://1drv.ms/p/s!AnTrX-2zU9L5l1R-KqZedODeAxNV?e=QVPZHG)
* [December 2020 IOT FUZZING - A SURVEY OF TWO RECENT APPROACHES​](https://1drv.ms/p/s!AnTrX-2zU9L5lyw6D-eLEc1MOrlT?e=nSbP7c)

## Research that RIVER is based upon

> Work in progress

## RIVER specific research

Scientific publications related to River can be found below (in **bold** are the most recommended reads):
- **B. Ghimis, M. Paduraru, A. Stefanescu. [RIVER 2.0: An Open-Source Testing Framework using AI Techniques](http://alin.stefanescu.eu/publications/pdf/langeti20-river.pdf). In Proc. of LANGETI'20, workshop affiliated to ESEC/FSE'20, pp. 13-18, ACM, 2020.**
- C. Paduraru, M. Paduraru, A. Stefanescu. [Optimizing decision making in concolic execution using reinforcement learning](http://alin.stefanescu.eu/publications/pdf/amost20.pdf). In Proc. of A-MOST'20, workshop affiliated to ICST'20, pp. 52-61, IEEE, 2020.
- **C. Paduraru, B. Ghimis, A, Stefanescu. [RiverConc: An Open-source Concolic Execution Engine for x86 Binaries](http://alin.stefanescu.eu/publications/pdf/icsoft20-river-camera-ready.pdf). In Proc. of 15th Int. Conf on Software Technologies (ICSOFT'20), pp. 529-536, SciTePress, 2020.**
- C. Paduraru, M. Melemciuc, B. Ghimis. Fuzz Testing with Dynamic Taint Analysis based Tools for Faster Code Coverage. In Proc. of 14th Int. Conf on Software Technologies (ICSOFT'19), pp. 82-93, SciTePress, 2019.
- C. Paduraru, M. Melemciuc. An Automatic Test Data Generation Tool using Machine Learning. In Proc. of 13th Int. Conf on Software Technologies (ICSOFT'18), pp. pp. 506-515, SciTePress, 2018.
- C. Paduraru, M. Melemciuc, M. Paduraru. Automatic Test Data Generation for a Given Set of Applications Using Recurrent Neural Networks. Springer CCIS series, vol. 1077, pp. 307-326, Springer, 2018.
- C. Paduraru, M. Melemciuc, A. Stefanescu. [A distributed implementation using Apache Spark of a genetic algorithm applied to test data generation](http://alin.stefanescu.eu/publications/pdf/pdeim17.pdf). In Proc. of PDEIM'17, workshop of GECCO’17, GECCO Companion, pp. 1857-1863, ACM, 2017.
**- T. Stoenescu, A. Stefanescu, S. Predut, F. Ipate. [Binary Analysis based on Symbolic Execution and Reversible x86 Instructions](http://alin.stefanescu.eu/publications/pdf/fundamenta17.pdf), Fundamenta Informaticae 153 (1-2), pp. 105-124, 2017.**
- T. Stoenescu, A. Stefanescu, S. Predut, F. Ipate. [RIVER: A Binary Analysis Framework using Symbolic Execution and Reversible x86 Instructions](http://alin.stefanescu.eu/publications/pdf/fm16.pdf). In Proc. of 21st International Symposium on Formal Methods (FM'16), LNCS 9995, pp. 779-785, Springer, 2016.

## Papers that inspired the further developments on RIVER

- N. Redini, A. Machiry, R. Wang, et. al. [KARONTE: Detecting Insecure Multi-binary Interactions in Embedded Firmware](https://seclab.cs.ucsb.edu/files/publications/redini2020_karonte.pdf). 2020 IEEE Symposium on Security and Privacy (SP), May 2020, DOI: 10.1109/SP40000.2020.00036
  - Static analysis of embedded-device firmware, especially interesting that it analyzes communication between binaries.
  - **What we want to do better** - Dynamic analysis of vulnerabilities in the binary communication**

![Karonte](https://ibb.co/VQ3q7Lt)

- [Literature review october 2020](https://1drv.ms/p/s!AnTrX-2zU9L5lgAz5EQLqtAWSYUg)

## Further research in the field

- [FuzzConn 2020](https://www.fuzzcon.eu/event-recap-20200908)
