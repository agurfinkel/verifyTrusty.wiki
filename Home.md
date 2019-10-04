# Welcome to the verifyTrusty wiki!

## Documentation about ARM TrustZone
 * [TEE Reference Documentation](https://www.arm.com/why-arm/technologies/trustzone-for-cortex-a/tee-reference-documentation)
 * [White Paper](http://infocenter.arm.com/help/topic/com.arm.doc.prd29-genc-009492c/PRD29-GENC-009492C_trustzone_security_whitepaper.pdf?_ga=2.216720671.800993284.1560349647-421009452.1560349647)

## Articles about Trusty 
 * [Main Trusty page](https://source.android.com/security/trusty)
 * [A Masters thesis](https://www.ru.nl/publish/pages/769526/scriptie_tim_cooijmans.pdf). Good overview of TEE OS and potential attacks.
 * [Another Master's thesis] (http://www.cs.technion.ac.il/users/wwwb/cgi-bin/tr-get.cgi/2019/MSC/MSC-2019-03.pdf). The related work chapter contains references to many attacks.

## Trustlets
 A trustlet is a secure application running on TEE OS.
 Example trustlets in trusty source tree:
 * [keymaster and keystore ](https://source.android.com/security/keystore) 
 * [sample app](https://android.googlesource.com/trusty/app/)


## Attacks  
* [attacking Arm's trustzone](https://blog.quarkslab.com/attacking-the-arms-trustzone.html).
  Overview of two attacks. One in the monitor (failure to check user given address). Another in a trustlet (user-controlled call to `memcpy`). References to other blog posts that provide more details on how the attacks can be exploited.
* [attacking qualcomm's trustzone](http://bits-please.blogspot.com/2015/08/exploring-qualcomms-trustzone.html?m=1)
 A detailed description of analyzing binary TrustZone image. Referred to in the first blog post. Many details on disassembly that are not very relevant. Good description of components involved in the attack, which is very relevant.
* https://googleprojectzero.blogspot.com/2017/07/trust-issues-exploiting-trustzone-tees.html
* external/lk/kernel/port.c line 190: Possible race condition. A port with the same name could have been created by another thread at this point.
* https://www.blackhat.com/docs/us-14/materials/us-14-Rosenberg-Reflections-On-Trusting-TrustZone-WP.pdf
  Exploiting integer overflow errors to execute arbitrary code inside TEE
## Building Trusty
Our experience in building trusty

To compile, follow the instructions in the [trusty website](https://source.android.com/security/trusty/download-and-build)

#### Getting the Dependency List for A Specific File
* Install [BEAR](https://github.com/rizsotto/Bear) - a compilation database for clang which generates a JSON file `compile_commands.json` during build
* In `trusty/trusty/vendor/google/aosp/scripts/build.py generic-arm64`, change line 112 to:
```python
  if project == "generic-arm32-debug":
      cmd += "; bear make " + project + " -j " + str(args.jobs) + " -S "
```
* Run `trusty/trusty/vendor/google/aosp/scripts/build.py generic-arm64`
* In the current folder, a compilation commands file `compile_commands.json` will be generated. In this file, search for the file name of interest, copy the arguments
* Paste the arguments to a .sh file, get rid of the quotes, commas and line breaks, run the .sh file to get the object file

## From Werner
  * https://www.linuxfoundation.org/press-release/2019/08/new-cross-industry-effort-to-advance-computational-trust-and-security-for-next-generation-cloud-and-edge-computing/
  * https://github.com/enarx/enarx.github.io/wiki/Enarx-Introduction
  * https://openenclave.io/sdk/

  * https://asylo.dev/
  * https://github.com/project-oak/oak
