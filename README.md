---
---
---



<h4 align="center">

**```Below Zero Labs```**

</h4>



<h1 align="center">

**```Bootkits & Rootkits Development```**

</h1>



<h3 align="center">

Analyzing, Building and Deploying Malware from Boot to Kernel

</h3>



<p align="center">
	<img src="Images/Logos/Training.png" alt="Bootkits & Rootkits Development training" />
</p>



<p align="center">
	This README shares the research and technical material behind the course.<br>
	For the complete programme, visit<br>
	<a href="https://belowzerolabs.com/Trainings/01Bootkits-Rootkits-Development.html">
	Bootkits & Rootkits Development on Below Zero Labs</a>
</p>



---
---
---



## ***📑 Table of Contents***

- [The Research Behind This Training](#ToC_Introduction)
- [What This Training Is](#ToC_Training)
- [What You Will Be Able to Do](#ToC_Outcomes)
- [Four Training Formats](#ToC_Formats)
- [How We Teach](#ToC_Methodology)
- [Who Should Attend](#ToC_Audience)
- [Prerequisites and Equipment](#ToC_Requirements)
- [What We Provide](#ToC_Provided)
- [4-Day Programme](#ToC_4Day)
- [3-Day Programme](#ToC_3Day)
- [2-Day Kernel Rootkit Programme](#ToC_2DayRootkits)
- [2-Day UEFI Bootkit Programme](#ToC_2DayBootkits)
- [Certification and Alumni](#ToC_Certification)
- [Resources](#ToC_Resources)
- [Conference Talks](#ToC_ConferenceTalks)
- [Who We Are](#ToC_WhoWeAre)



---
---
---



<div id='ToC_Introduction'/>

## ***🐙 Why We Built This Training***

In 2022, we kept coming back to a problem in offensive security. A Red Team could study the bootkits and rootkits attributed to highly capable threat actors, but studying them was very different from being able to reproduce those capabilities in an authorised operation. Public reporting described firmware implants, kernel malware and, in some cases, tools associated with state intelligence programmes. Yet a team that wanted to emulate that level of access faced a formidable task: it needed people who understood UEFI, operating-system internals, reverse engineering and vulnerability research, plus the time to turn that knowledge into working software. For most teams, that meant years of work before a realistic boot-to-kernel exercise was even possible.

We wanted to change that. Our path began with spyware development in 2022 and grew into research on kernel rootkits, UEFI bootkits and the vulnerabilities that can affect the protections around them. Instead of keeping the results behind a private service, we published source code, proofs of concept, exploits, papers and development material so that others could study and test the techniques themselves. That decision shaped everything that followed. [Abyss](https://github.com/TheMalwareGuardian/Abyss) was our first UEFI bootkit and, to our knowledge, the first complete open-source Windows UEFI bootkit framework to be publicly released. [Antarctic](https://github.com/TheMalwareGuardian/Antarctic) followed as the first publicly released open-source framework for a modern Linux UEFI bootkit; then Benthic, Gillyweed and Liminalis extended the work into Windows and Linux kernels. And alongside those projects, we published research on boot and kernel attack surfaces, including vulnerabilities and techniques relevant to deploying this class of malicious software.

We have been among the pioneers in making modern bootkit development public on both platforms. Antarctic was presented as the first publicly released open-source UEFI bootkit framework for Linux, with talks at Black Hat and Off By One Security. Abyss opened up a modern Windows implementation for researchers to inspect and extend, and we presented it at DEF CON. The projects draw on techniques seen in publicly analysed threat-actor malware, but the implementations and research are our own. We also wrote [*UEFI Bootkits and Kernel-Mode Rootkits Development - Infecting the Boot to Own the Kernel*](https://github.com/TheMalwareGuardian/Book-Bootkits-and-Rootkits-Development-Infecting-The-Boot-to-Own-the-Kernel). It is the first book devoted to developing modern UEFI bootkits and kernel-mode rootkits, rather than only analysing them after discovery. We have also shared related research at Hardwear.io, BSides and RootedCON, and we teach these subjects at universities and private organisations.

Publishing the malware source code, our research papers, and a book dedicated to modern bootkit and rootkit development was only part of the answer. People began asking us for a way to learn the whole subject with the authors in the room: where to start, how the projects fit together, which assumptions break on a different build, and how to move from reading a repository to making a change you can explain. Private groups also asked us to teach their teams. Those requests became this training and its four formats.

**This is the course we wish had existed when we started.** We put the tools, source code, vulnerable binaries, lab environments, exploits and years of accumulated lessons into a guided programme. You do not need to spend the first year collecting scattered references before your first meaningful experiment, as we did years ago. You can ask us why we took a particular route, reproduce it in your own VM, change it and see what happens. We want students to leave with more than a finished malware: we want them to understand the decisions, failures and investigations that make the malware possible, and to have a route for continuing their own work afterward.

This is the only training that brings this body of publicly released bootkit, rootkit and exploitation research together with the people who created it. We have spent years **building and publishing** the projects used in class, and we teach the decisions and investigations behind them. It brings firmware, boot chain, kernel, Windows, Linux, development and exploitation research into one curriculum. The four-day format is the special, most expansive version; the three-day format is our standard course; and the two focused courses give a full two days to either kernel rootkits or UEFI bootkits. Whichever format you choose, expect a demanding practical experience and direct contact with the researchers who created the material.



---
---
---



<div id='ToC_Training'/>

## ***🧭 What Happens in the Classroom***

We teach this training the way we conduct our own research: by breaking a complex problem into smaller questions and testing them one at a time. We introduce a concept, demonstrate a working example, and then give you the code and tools to explore it yourself. You compile it, run it in your lab, change something, and investigate the result. As the course progresses, those experiments show you how the pieces of a rootkit or bootkit fit together.

We provide the frameworks, examples, lab environments, vulnerable binaries, exploits, and documentation. You are not expected to write an entire implant from scratch during a short course; that would leave little time to understand the difficult parts. Instead, you work with projects we have already built. You identify the component relevant to the lesson, modify it, compile it, debug it, and explain what happened. If you have more experience or progress faster, you can take the work further by designing an extension of your own.

Every day has a morning and an afternoon block, each leading to a practical milestone. **Across all formats, we aim for roughly 70% hands-on work and 30% explanation and demonstration**. Even that 30% is active: while we explain a technique, you build a map of the concepts, the questions they raise, and the small projects that could help you investigate them. Some of those projects become exercises during class; others give you a clear path for continuing your research afterward.

Expect to spend most of the day reading, modifying and developing code, then compiling, testing and debugging it with us. We adjust the pace to the group, but the goal is the same in every format: you should leave understanding what you built, what you observed, and what you would investigate next.



---
---
---



<div id='ToC_Outcomes'/>

## ***🎯 What You Will Be Able to Do***

This is an offensive development training. The depth depends on the format you attend: the four- and three-day programmes cover bootkits and rootkits together, while each two-day programme focuses on one. By the end of the relevant training, you will be able to:

- **🧠 Understand the attack surface from UEFI to the kernel:** follow the Windows and Linux boot processes, identify where malicious code can gain control, and understand how a bootkit and a rootkit work together.
- **🛠️ Build an offensive research lab:** prepare the virtual machines, firmware, toolchains and debuggers needed to develop malware, test exploit chains and experiment with bypassing boot and kernel protections.
- **🥾 Develop UEFI bootkit components:** build and modify UEFI binaries, study boot-chain hooking and patching techniques, and understand the stages involved in developing a complete bootkit.
- **🧬 Develop kernel-mode rootkit components:** build and modify Windows drivers and Linux kernel components, and work with techniques for manipulating processes, files, drivers and network activity, including techniques to blind EDRs.
- **🐙 Work with complete malware frameworks:** compile, run, debug and modify the bootkits and rootkits provided in the course. You will work on both isolated proofs of concept and complete projects, so you can see how individual techniques become a working implant.
- **🔬 Reverse engineer and debug low-level targets:** investigate UEFI binaries and kernel components, use firmware and kernel debuggers, and identify the code and behaviour relevant to your next modification or exploit.
- **⚔️ Research and exploit kernel vulnerabilities:** study vulnerable signed drivers, reproduce guided BYOVD exercises and understand how kernel exploitation can support rootkit deployment, protection bypasses and EDR-killer techniques.
- **🔓 Research and exploit UEFI vulnerabilities:** investigate vulnerable signed UEFI applications, reproduce guided BYOVUA exercises and understand how those weaknesses can enable Secure Boot bypass and bootkit deployment.
- **🪝 Build a boot-to-kernel attack chain:** in the formats covering both domains, combine vulnerability exploitation, a UEFI bootkit and a kernel rootkit into a working demonstration based on techniques associated with advanced threat actors.
- **🎯 Apply the capability to Red Team operations:** understand where bootkits and rootkits fit into authorised adversary emulation, what an engagement needs to support this kind of operation, and how to plan and present a specialised boot-and-kernel assessment service.
- **🚀 Continue developing your own tooling:** use the source code, exploits, book, research papers and alumni community to extend the supplied projects or build new components after the training.

You will not leave having only watched an attack demonstrated. You will have compiled, modified, debugged and used the components yourself, and you will understand how to keep developing them for your own authorised offensive research.



---
---
---



<div id='ToC_Formats'/>

## ***🗓️ Four Training Formats***

| Format | Place in the programme | Main work |
|:--|:--|:--|
| **[4 days - extended programme](#ToC_4Day)** | Reserved for private training and leading security conferences that can offer four full days  | Windows and Linux bootkit and rootkit development, debugging, vulnerability exploitation and full-chain deployment |
| **[3 days - standard programme](#ToC_3Day)** | The standard Bootkits & Rootkits Development training | Windows-focused bootkit and rootkit development, exploitation and deployment, with selected Linux examples |
| **[2 days - kernel rootkits](#ToC_2DayRootkits)** | Focused specialisation | Windows rootkit techniques, development and exploit-assisted deployment, with a brief introduction to Linux |
| **[2 days - UEFI bootkits](#ToC_2DayBootkits)** | Focused specialisation | Malicious UEFI components, Windows bootkit modification and exploit-assisted deployment, with a brief introduction to Linux |

These outlines show what each format covers, but every conference edition is planned around its own schedule and audience. Once a training is confirmed, we will add it to the [calendar](https://belowzerolabs.com/Trainings/Calendar/) and link to that event's specific information, including any changes to the programme. If you need to know which CVEs, exploits, malware projects or techniques we expect to cover in a particular edition, [contact us](https://belowzerolabs.com/Contact/) and we can discuss the details with you.



---
---
---



<div id='ToC_Methodology'/>

## ***🧩 How We Teach: Small Projects That Fit Together***

When people first see the complete source tree of a bootkit or rootkit, the number of moving parts can make the project feel impenetrable. We do not start at the finished system. We start with the question that each part answers: what runs at this stage, what interface is available, what protection is in place, and what observation would show that our understanding is correct? Each answer becomes a small project that can be built and tested on its own.

That is why even the conceptual parts of class are practical. Students build a mind map of the boot process, kernel components, relevant protections, CVEs, research references and the mini-projects needed to investigate them. If we discuss Secure Boot, the map leads to a controlled signing and verification experiment. If we discuss a kernel object, it leads to a debugger session and a small source change. If a repetitive analysis task appears, it can become a short script or extension. The map grows throughout the course and gives each student a way to connect a detailed exercise to the larger research goal.

| What we are trying to understand | A small project that makes it observable |
|:--|:--|
| How a UEFI application runs | Build a minimal EDK II application and inspect it in QEMU/OVMF |
| Where the firmware hands control to the OS | Trace the lab boot path and compare it with a documented reference |
| What Secure Boot verifies | Configure a lab key and record the result of a signing test |
| How a Windows driver starts and communicates | Compile a minimal KMDF example and inspect it in WinDbg |
| How Linux loads kernel code | Compile a minimal LKM and inspect kernel messages |
| What a supplied rootkit feature changes | Modify one bounded component, rebuild and compare observations |
| How a vulnerability affects the model | Reproduce and exploit an instructor-selected CVE |
| How the larger project is organised | Trace one supplied framework component from source to observed behaviour |

Once you understand what a small project demonstrates, we show you where that same technique appears in a complete bootkit or rootkit. You then work with the complete framework we provide: compile it, locate the relevant component, change its behaviour and test the result in your own lab. This progression lets you understand each technique on its own before seeing how it contributes to the larger malware project. The instructors demonstrate the work and stay with you as you reproduce it, so each session builds on something you have already seen and used.

Providing the source code, exploits and lab environments is what makes that pace possible. We can move from a small example to a complete project without spending most of the course writing boilerplate or preparing machines. You still do the practical work yourself, but you spend your time on the decisions that matter: understanding the code, choosing what to modify, compiling it and seeing the technique work. By the end of the training, the individual exercises should no longer feel like separate labs; you should be able to see how they come together in a bootkit, a rootkit or, in the longer formats, a complete boot-to-kernel chain.



---
---
---



<div id='ToC_Audience'/>

## ***👥 Who Should Attend - And Who Should Not***

If you want to build and deploy bootkits or rootkits yourself, this training gives you the projects, exploits and lab time to do it. It is especially relevant to:

- **Red Team operators** developing boot and kernel capabilities for authorised operations.
- **Malware analysts and reverse engineers** who want to build and debug the techniques they usually analyse.
- **Vulnerability researchers** working on UEFI components, signed drivers or kernel attack surfaces.
- **Security engineers** testing boot and kernel protections against real implementations.

You do not need to have built a bootkit or a rootkit before joining us. Part of the reason we created the training is to give people a way into this work: we provide the source code, exploits and prepared labs, then guide you from small techniques to complete malware projects. If you have already developed a driver, a UEFI application or an implant of your own, that experience is welcome, but it is not an entry requirement. What you do need is enough C, operating-system and lab experience to follow the practical work; the specific prerequisites are listed below.

If you are still learning those foundations, the pace may be difficult: you will spend far more time reading, modifying and running code than listening to lectures.

Some attendees may already have developed a driver, a bootkit or a rootkit and want to take that experience further. You can compare our malware and exploit research with your own work, see how we use vulnerabilities to deploy the projects in the lab and spend time with us on techniques you have not tried. People who have built modern bootkits and rootkits across both Windows and Linux are few, but the course can still give them another set of implementations and approaches to investigate.


---
---
---



<div id='ToC_Requirements'/>

## ***💻 Prerequisites and Equipment***

### ***✅ Required knowledge***

- Solid C programming: read, change and debug unfamiliar low-level code.
- Working knowledge of processes, threads, memory, system calls, applications, drivers and user/kernel privilege boundaries.
- Familiarity, at least conceptually, with Secure Boot, driver signing and kernel-integrity mechanisms such as DSE, PatchGuard, VBS/HVCI, and Lockdown Mode.
- Basic x86-64 assembly reading and the ability to follow disassembly.
- Comfort with Windows and Linux command lines, VM setup and technical troubleshooting.

### ***💡 Helpful background***

Exposure to Windows drivers (WDK/KMDF), Linux kernel modules, WinDbg or GDB, reverse-engineering tools like IDA or Ghidra, UEFI/EDK II and firmware security will help, especially in the two-day tracks. But we do not require previous bootkit or rootkit development.

### ***🧳 Bring to class***

- An **x86-64 laptop** under your administrative control, ideally with a Windows host. Intel VT-x or AMD-V must be available; enable nested virtualization where required by the lab. ARM-only hosts are not recommended for these x86-64 exercises.
- **32 GB RAM strongly recommended**; **16 GB minimum** if the VMs run sequentially. **At least 250 GB free SSD storage** for VMs and toolchains.
- VMware Workstation/Fusion or another instructor-approved compatible hypervisor, with licensing appropriate to your use; QEMU/OVMF and the relevant tools installed using the pre-course guide.
- A charger, the appropriate power adapter, and a USB port or adapter for course media. An external mouse or second screen is useful.

### ***🛠️ Pre-course setup***

We send a setup guide and short reading list ahead of class. Arrive with the base environment prepared: two Windows 11 VMs (development and target), an Ubuntu VM, and the relevant EDK II, QEMU, WDK and Linux build tools. Scripts and configurations help automate setup, but you should know how to inspect and modify the environment.



---
---
---



<div id='ToC_Provided'/>

## ***📦 What We Provide***

We prepare the projects and labs before you arrive so the training can focus on developing malware and exploiting the vulnerabilities used to deploy it. We give you a **course USB** with the material for your format so you can work from a local copy during class. You will also find that same material on the **alumni platform**, where you can access it again after the training:

- **Development environments:** VM images and configurations, toolchains, setup guides and scripts that automate lab preparation, builds and deployment in the supported targets.
- **Complete malware projects:** bootkit and rootkit source code for Windows and Linux, with the build material needed to compile, modify and debug the projects used in class.
- **Isolated techniques:** small UEFI and kernel proof-of-concept projects that let you study one malicious behaviour before finding it in a complete implementation.
- **Exploitation material:** dozens of our own exploit PoCs, vulnerable binaries and CVE labs for the boot-chain and kernel techniques covered by your format.
- **Research references:** slides, lab notes, debugging guides, our book, papers, conference talks and links to more than 30 related projects.
- **Alumni group:** access to a space where you can ask us questions, discuss your projects with other students and join free classes or demonstrations when we have new research to explore together.
- **Lifetime access to updates:** new material and updates we add to the training format you attended, available through the alumni platform.


---
---
---



<div id='ToC_4Day'/>

## ***🗓️ 4-Day Programme - The Special Extended Training***

The four-day programme covers bootkit and rootkit development across both Windows and Linux. It is designed for private teams and conferences that can dedicate four full days to the training. We begin with the development environment and the first malicious UEFI and kernel components, then spend a day building and modifying rootkits and another working with UEFI bootkits. On the final day, students exploit the vulnerabilities used to deploy them and bring the components together in a complete attack chain. The additional time allows us to explore more techniques on both platforms, work through more examples and give students greater scope to modify the projects with the instructors.

### ***🧠 Day 1, Morning - Foundations, Methodology and the Complete Research Map***

Before we ask anyone to build an implant, we want them to see the attack as a whole: where execution begins, where it crosses into the operating system, and what an attacker needs to control at each point. Public cases give that journey a concrete shape. Students then turn the discussion into their own research map, linking each protection and attack surface to a small experiment they will carry out during the course.

- **Our research and the course material:** how the public projects evolved, what each framework demonstrates, and where the book, papers, reference malware, CVE research and 30+ repositories fit into the training.
- **UEFI foundations:** firmware execution stages, Boot Services and Runtime Services, UEFI applications, UEFI drivers, DXE runtime drivers and the role of EDK II.
- **Windows and Linux boot processes:** how execution moves from UEFI and the EFI System Partition (ESP) through the boot components to the operating-system kernel. We introduce the main files involved on each platform so students can see where a bootkit can intervene.
- **Bootkit and rootkit infections in the wild:** examples from publicly analysed campaigns attributed to advanced threat actors. We trace which boot or kernel components the malware affected, what it was trying to achieve and how the bootkit and rootkit parts worked together.
- **Operating-system foundations:** user mode and kernel mode, privilege boundaries, system calls, Windows driver models and Linux kernel modules.
- **Kernel rootkit techniques:** an introduction to the malicious techniques students will build later, including kernel-object manipulation, hooking, file and network filtering, and callback removal.
- **Protections and attack surfaces:** UEFI Secure Boot and the DBX revocation list; Windows driver signing, DSE, PatchGuard, VBS, HVCI and the Microsoft vulnerable driver blocklist; Linux module-signature enforcement and Lockdown Mode. We distinguish boot-time entry points from access obtained after the kernel starts.
- **Vulnerability-based deployment:** examples of signed vulnerable drivers (BYOVD) and signed vulnerable UEFI applications (BYOVUA), with an overview of how the selected CVEs can be used to deploy a rootkit or bootkit.
- **The project map:** we give students a structured view of the complete chain and the mini-projects behind it. As we introduce each concept, they add the PoC, build environment and technique they will use to investigate it.

> **Morning outcome:** a personal map of the boot-to-kernel chain and a sequence of mini-projects that will guide the next four days.

### ***🛠️ Day 1, Afternoon - Build the Environment and Run the First Components***

The map now becomes code. This afternoon is about getting comfortable moving between firmware, Windows and Linux without losing sight of where a component executes. Students make their first builds, change them and watch the result in the prepared targets. By the end of the block, the environments are no longer just a collection of tools: they are places where students can test an idea and see what their code actually did.

- Prepare the **Windows 11 development and target VMs** and the **Ubuntu VM** used for the Windows and Linux exercises.
- Set up **QEMU/OVMF** as the lab for UEFI development and debugging, Secure Boot bypass experiments, and the UEFI vulnerability exploitation exercises used later in the course.
- Check the **EDK II**, **WDK** and Linux kernel build environments; understand how each toolchain produces the UEFI application, Windows kernel-mode driver or Linux LKM used later in the course.
- Compile and run a minimal **UEFI application** (the starting point for developing a UEFI bootkit) in the firmware lab.
- Compile and load a minimal **Windows kernel driver** (the starting point for a Windows kernel rootkit) and a **Linux LKM** (the starting point for a Linux kernel rootkit), then make a small change to each and observe the result.
- Begin an independent mini-project chosen from the morning's map while instructors help with the first build.

> **Afternoon outcome:** working Windows, Linux and UEFI labs, plus the first malware PoCs compiled and run by each student.

### ***🧬 Day 2, Morning - Compile Rootkit Techniques on Windows and Linux***

A rootkit is easier to understand when its individual capabilities are visible before they are buried in a larger codebase. We therefore begin with small pieces of kernel code that students can run and change, asking what each one can hide, intercept or communicate. Once they have seen those effects in Windows and Linux, the full projects we open later have a purpose and a structure they can recognise.

- **Driver foundations and command channel:** KMDF, device objects, IRPs and IOCTLs; how a user-mode application communicates with a Windows kernel driver and why that interface matters later in the exploitation labs.
- **DKOM and kernel objects:** process and driver visibility, including the objects a rootkit can manipulate and the stability issues that come with changing kernel state.
- **File-system techniques:** Windows minifilters and legacy file system filter drivers, including file and directory visibility; compare those with the Linux file and process interception examples.
- **Callbacks and security products:** process, image, handle and registry callbacks, including how rootkits remove selected notifications to blind EDRs.
- **Keyboard filtering:** compile a kernel keyboard-filter/keylogger PoC as its own technique.
- **Network filtering and visibility:** study Windows Filtering Platform (WFP) and NDIS techniques for inspecting, filtering and changing what network activity is visible.
- **Networking from the kernel:** use Winsock Kernel (WSK) to understand how a rootkit can establish network communication, including a command-and-control channel running from kernel mode.
- **Linux kernel techniques:** LKM-based hooking, ftrace, kprobes and eBPF, with examples affecting process, file and network behaviour.
- **Hands-on work:** compile several isolated techniques, modify selected code and verify their behaviour in the prepared Windows and Linux VMs.

> **Morning outcome:** several rootkit techniques compiled and tested independently, with students able to explain where each one fits in a larger implant.

### ***🔬 Day 2, Afternoon - WinDbg, Kernel Debugging and Complete Rootkits***

This is where the isolated experiments become a working rootkit. Students move through a complete project with the confidence to change a real feature and test the result, while WinDbg gives them another way to see what the code is doing inside the kernel. Recreating a technique by hand and then scripting it is especially useful here: it connects the source code, the kernel objects and the effect on the target machine.

- Compile and run complete **Windows and Linux rootkit projects**, including our frameworks and selected reference projects; locate the morning's techniques in their source trees.
- Modify a feature in a full rootkit, rebuild it and test the changed behaviour on the target VM.
- Configure **WinDbg** for kernel debugging and inspect the objects and driver state relevant to the selected rootkit technique.
- Recreate a **DKOM object modification** manually in WinDbg and study **token abuse for privilege escalation**, then compare what the debugger shows with the code compiled earlier.
- Turn the manual kernel-object exercise into a **WinDbg script**, showing how a technique first observed in the debugger can be repeated and automated.
- Return to the individual rootkit PoCs with what you learned in WinDbg: modify a technique further, investigate another one from the supplied material and use the debugger to understand the result.

> **Afternoon outcome:** a modified complete rootkit running in the lab, several compiled technique examples, and a kernel-debugging and scripting workflow students can reuse.

### ***🥾 Day 3, Morning - Windows and Linux Boot Chains, UEFI PoCs and Debugging***

The previous day ended in the kernel; now we move to the code that runs before the kernel has control. That change in perspective is what makes bootkit development interesting: the target is no longer only a driver or kernel object, but the sequence of components that starts the operating system. Students find the places a bootkit can intervene, then try those ideas in small UEFI programs before working with a complete implant.

- Trace the **EFI System Partition (ESP)** and the Windows path through UEFI, bootmgfw.efi, winload.efi and ntoskrnl.exe; identify the functions and transitions the course bootkits hook or patch. Compare the Linux path used in the lab: UEFI, shimx64.efi, grubx64.efi, the compressed kernel image (vmlinuz) and the decompressed kernel (vmlinux), including module-signature checks and Lockdown Mode.
- Compare public bootkit implementations, including ours and third-party research, and map the functions and structures they target.
- Reverse engineer the relevant boot binaries and use the supplied **signature-extraction tools** to locate the functions the bootkits will hook and the code they will patch in the selected builds.
- Compile isolated malicious **UEFI application and driver PoCs**: Boot Services and Runtime Services hooking, UEFI networking, disk access and writing to the ESP, plus early interception of the Windows or Linux boot path.
- Build a **QEMU/OVMF Secure Boot lab** for signing, verification, UEFI debugging and the bypass research used in the vulnerability exercises.
- Configure **QEMU/OVMF with GDB** and debug a UEFI binary while it runs, connecting the boot-chain map to the code students see.

> **Morning outcome:** boot-chain maps for Windows and Linux, several compiled UEFI technique examples, and working Secure Boot and UEFI-debugging labs.

### ***🪝 Day 3, Afternoon - Build and Modify Complete Windows and Linux Bootkits***

Having seen the individual UEFI techniques run, students can now recognise why each part of a full bootkit exists. We follow the Windows and Linux projects through the boot stages, choose a behaviour to change and build the result. The important moment is seeing the modified component execute during startup: the hooks and patches stop being diagrams and become code the student can trace in the lab.

- Walk through the architecture of the supplied **Windows and Linux UEFI bootkits**, connecting each component to the stages mapped in the morning.
- Study **Boot Services and Runtime Services hooks**, then follow how the supplied bootkits hook or patch selected functions in the Windows and Linux boot components identified that morning.
- Modify selected hooking, patching or custom-payload behaviour in a provided base and rebuild the UEFI binaries.
- Compile and test complete Windows and Linux bootkits in the prepared VMs.
- Use firmware debugging and boot logs to inspect the changed component and observe how the project interacts with the configured OS protections.
- Compare the lab result with public bootkit research so students can see different implementations of the same broader attack ideas.

> **Afternoon outcome:** modified complete bootkit projects compiled and running in the Windows and Linux labs, with students able to trace where their changes execute.

### ***⚔️ Day 4, Morning - Exploitation: BYOVD and BYOVUA***

Building an implant is only part of the offensive problem. A real target also has signing rules and platform protections, so this morning asks what kind of vulnerability can give an operator the access needed to deploy that code. Students work with our vulnerable-driver and signed-UEFI-application research, exploit selected cases and see how the resulting capabilities connect to the rootkits and bootkits they have already built.

- **BYOVD - vulnerable signed drivers:** investigate and exploit Windows driver CVEs from the 2020-2026 research set. The selected labs cover kernel read, write and memory-mapping capabilities.
- **Kernel-level objectives:** use those capabilities in the prepared targets to study DSE bypass, PatchGuard and KASLR research, unsigned kernel-driver loading and EDR-killer techniques.
- **BYOVUA - vulnerable signed UEFI applications:** investigate and exploit UEFI CVEs from the same period, including flaws in signed UEFI shells, recovery components and signed binaries that implement custom PE loaders.
- **Boot-time attack techniques:** examine pointer-corruption bugs, leaked signing keys, custom loaders in signed UEFI binaries and NVRAM variable-shadowing attacks, then study how the selected cases can bypass Secure Boot, Bitlocker or affect bootloader protections.
- **Deployment labs:** run the selected driver and UEFI exploits in the prepared environments and use their results to deploy the corresponding rootkit or bootkit.

> **Morning outcome:** guided exploitation results for vulnerable kernel drivers and UEFI applications, with a clear picture of which protections and deployment paths each case affects.

### ***🚀 Day 4, Afternoon - Combine the Exploits, Bootkit and Rootkit***

The final block is where the separate lab results become one operation. Students connect an entry point to the bootkit or rootkit it can deploy and follow execution far enough to understand the complete path, rather than treating exploitation and malware development as unrelated skills. We then use that working chain to discuss how a Red Team could scope, demonstrate and explain this capability in an authorised engagement.

- Bring the selected **BYOVD and BYOVUA exercises** together with the bootkit and rootkit components built earlier in the course.
- Compile and test the chosen full chain on the prepared target, following it from the entry point through boot and into the kernel.
- Confirm the behaviour of the modified bootkit and rootkit in the lab and use the debuggers to understand the chain as a whole.
- Discuss **Red Team, adversary-emulation and boot/kernel assessment** scenarios, including how to plan such work and present it to a client.
- Introduce the **alumni platform and CBRD route**: students can stay in contact with us as they develop their own bootkit, rootkit, exploit or boot-and-kernel toolset. We want them to take the knowledge beyond the classroom: publish original research, present their work at a security conference or build a specialised Red Team service around these capabilities. When they have a project of their own, they can bring it to us for a technical demonstration and discuss the CBRD certification. We encourage them to share their work publicly when they can, but we can review it privately when disclosure is not possible.


> **Afternoon outcome:** an integrated boot-to-kernel attack lab assembled from the techniques, malware projects and exploits students worked with over the four days.



---
---
---



<div id='ToC_3Day'/>

## ***🗓️ 3-Day Programme - The Standard Training***

The three-day programme is the standard **Bootkits & Rootkits Development** training. Its practical path is centred on **Windows**: students build a kernel rootkit, develop a UEFI bootkit, and work with vulnerable signed drivers and UEFI applications to understand how both can be deployed. We also introduce Linux projects and techniques so participants can see how the research extends to another operating system, but the main hands-on chain in this format is Windows. Each day moves from the underlying concepts to code that students compile, modify and run themselves.

### ***🧠 Day 1, Morning - UEFI, the Boot Process and Kernel Foundations***

We open the standard course by tracing the path an attacker would need to understand before changing either the Windows boot chain or the kernel. Students see where the bootkit and rootkit sit, which protections stand in their way and why a signed vulnerable component can matter later. That shared picture gives the first practical builds a clear destination, while the Linux examples show how the underlying questions carry across platforms.

- **How we work:** each concept leads to a small proof of concept that students can compile and test before finding the same technique in a complete bootkit or rootkit.
- **UEFI foundations:** Boot Services, Runtime Services, UEFI applications and drivers, DXE runtime drivers, EDK II and the handoff to the operating system.
- **Windows boot process:** the components that run between UEFI and the kernel, how control passes between them and where a bootkit can intervene.
- **Kernel foundations:** user mode and kernel mode, system calls, Windows driver models, the WDK and an introduction to Linux kernel modules.
- **Malicious techniques:** an overview of boot-chain hooking and patching, kernel-object manipulation, file and network filtering, and callback removal.
- **Security mechanisms:** Secure Boot and DBX; Windows driver signing, DSE, PatchGuard, VBS, HVCI and the Microsoft vulnerable driver blocklist; plus Linux module-signature enforcement and Lockdown Mode as comparison points.
- **Vulnerability-based deployment:** examples of signed vulnerable drivers (BYOVD) and signed vulnerable UEFI applications (BYOVUA), introducing the CVEs that students will investigate and exploit on Day 3.
- **Research material:** our bootkits, rootkits, exploit repositories, vulnerable binaries, book and papers, alongside selected projects published by other researchers.

> **Morning outcome:** students understand the UEFI-to-kernel path and the role of the components they will begin compiling that afternoon.

### ***🛠️ Day 1, Afternoon - Development Environment and First Builds***

The first afternoon puts that picture into the students’ hands. Bringing up the target machines and building a small UEFI application and Windows driver lets them see the difference between code that runs during boot and code that runs in the kernel. A small change to each is enough to establish the development loop they will use for the malicious techniques that follow.

- Prepare the **Windows 11 development and target VMs** and the **Ubuntu VM** supplied for the course.
- Set up **QEMU/OVMF** for UEFI development and debugging, Secure Boot bypass experiments and the later UEFI vulnerability exploitation labs.
- Check the **EDK II**, **WDK** and Linux kernel build environments; understand how each toolchain produces the UEFI application, Windows kernel-mode driver or Linux LKM used later in the course.
- Compile and run a minimal **UEFI application** (the starting point for a bootkit) in the firmware lab.
- Compile and load a minimal **Windows kernel driver** (the starting point for a Windows rootkit); use a Linux LKM example to introduce the equivalent Linux build.
- Change a small part of the supplied code and observe the result before moving to malicious techniques.



> **Afternoon outcome:** working Windows and UEFI labs, a Linux example environment, and the first UEFI and kernel components compiled by each student.

### ***🧬 Day 2, Morning - Rootkit Techniques and the Complete Windows Rootkit***

Now students start turning basic kernel code into capabilities a rootkit can use. The morning moves through focused examples so they can see what communication, object changes, filtering and callbacks do on a running target. When they build the complete Windows rootkit, those features are already familiar pieces of code rather than names in a long source tree.

- **Driver communication:** KMDF, device objects, IRPs and IOCTLs; how a user-mode controller communicates with a Windows kernel driver.
- **DKOM and kernel objects:** techniques that manipulate kernel objects to affect process and driver visibility.
- **File-system techniques:** minifilters and legacy file system filter drivers used to change file and directory visibility.
- **Callbacks and keyboard filtering:** techniques involving process, image and handle callbacks to blind security products, alongside a kernel keyboard-filter/keylogger proof of concept.
- **Kernel networking:** Windows Filtering Platform (WFP), Network Driver Interface Specification (NDIS) and Winsock Kernel (WSK) examples covering network filtering, connection visibility and communication from kernel mode.
- **Linux comparison:** selected LKM, ftrace, kprobe and eBPF projects involving process, file and network behaviour.
- **Kernel debugging:** set up WinDbg, inspect a selected technique in the running kernel and use a short script to repeat part of the analysis.
- **Complete rootkit build:** compile and modify selected isolated PoCs, then build and run the complete Windows rootkit in the target VM.

> **Morning outcome:** several rootkit techniques compiled and modified, a working WinDbg setup and a complete Windows rootkit build running in the target VM.

### ***🥾 Day 2, Afternoon - Bootkit PoCs, Hooking and the First Complete Build***

With a Windows rootkit running, the next question is how to gain control before Windows reaches that kernel code. Students investigate the boot components, locate functions that can be hooked or patched and try the relevant ideas in small UEFI programs. The afternoon ends with those experiments placed inside a complete bootkit build, giving the class both sides of the boot-to-kernel project before the exploit labs begin.

- Follow the **EFI System Partition (ESP)** and the Windows chain through UEFI, bootmgfw.efi, winload.efi and ntoskrnl.exe; identify the boot functions and kernel transitions relevant to the supplied bootkit.
- Compile malicious UEFI application and driver PoCs for **Boot Services and Runtime Services hooking, UEFI networking, disk access and initial boot-chain interception**.
- Use the provided analysis tools to locate the functions the bootkit **hooks or patches** in the selected boot binaries, then connect those small PoCs to the complete framework.
- Locate the same techniques in the full framework and modify a selected component.
- Compile the **complete Windows UEFI bootkit** for the first time, ready to finish and refine it on Day 3.

> **Afternoon outcome:** bootkit technique PoCs compiled, a selected component modified and the first complete bootkit build, alongside the rootkit compiled that morning.

### ***⚔️ Day 3, Morning - Finish the Bootkit and Exploit Vulnerabilities***

The bootkit from the previous afternoon is finished and changed here, so students go into the exploit labs with malware they have actually built. We then turn to vulnerable signed drivers and UEFI applications: each selected case offers a different way to cross a protection that would otherwise block deployment. The aim is to connect the access gained from a real vulnerability to the rootkit or bootkit waiting behind it.

- Complete and modify the **Windows UEFI bootkit**, including the selected boot-chain hooks, patches and kernel-payload integration.
- Compile the final bootkit and rootkit combination in the course environment.
- Exploit a selected **signed vulnerable Windows driver** from the course CVE set, connecting kernel read/write access to DSE or KASLR defeat, unsigned rootkit loading and EDR-killer techniques.
- Exploit a selected **signed vulnerable UEFI application**, then discuss custom PE loaders, signed shells, leaked keys, NVRAM variable shadowing and BitLocker-related boot scenarios as further BYOVUA research.
- Use the supplied analyses, vulnerable components and exploits from our **2020-2026 CVE research collection** to understand both deployment paths. We exploit selected cases in class and provide others for continued research.

> **Morning outcome:** the modified complete bootkit and rootkit, together with results from the selected kernel and UEFI exploitation labs.

### ***🚀 Day 3, Afternoon - Complete the Chain, Explore Open Topics and Look Ahead***

The last afternoon belongs to the complete Windows attack path. Students bring their bootkit, rootkit and selected exploit together in the prepared target and trace how one stage enables the next. Once that chain is visible, we can spend time on the questions the group wants to take further, from debugger work to Linux examples, and discuss how this research can become an authorised Red Team capability or a new project of their own.

- Review and test the **bootkit + rootkit + exploitation** chain in the controlled target, connecting each part to the exercises completed during the training.
- Return to selected **WinDbg, UEFI debugging, scripting or Linux** topics if the group wants a more detailed practical demonstration.
- Discuss offensive applications such as firmware persistence assessments, boot-trust and BitLocker bypass scenarios, kernel-level adversary emulation and security-product bypass demonstrations.
- Explore how to scope and present a specialised boot-and-kernel **Red Team service** to a client.
- Introduce the **alumni platform and CBRD route**: students can stay in contact with us as they develop their own bootkit, rootkit, exploit or boot-and-kernel toolset. We want them to take the knowledge beyond the classroom: publish original research, present their work at a security conference or build a specialised Red Team service around these capabilities. When they have a project of their own, they can bring it to us for a technical demonstration and discuss the CBRD certification. We encourage them to share their work publicly when they can, but we can review it privately when disclosure is not possible.

> **Afternoon outcome:** a complete Windows-focused boot-to-kernel lab exercise, time to deepen the topics most useful to the group and a clear route for continuing toward certification.



---
---
---



<div id='ToC_2DayRootkits'/>

## ***🧬 2-Day Programme - Kernel Rootkit Development and Deployment***

The two-day rootkit course concentrates **primarily on Windows**. Students prepare a driver-development and WinDbg lab, compile individual malicious techniques, modify a complete rootkit and then use a vulnerable-driver exercise to study its deployment. Selected Linux LKM and eBPF projects show how some of the same capabilities are built on another platform and provide a starting point for further work. UEFI bootkit development is covered in the separate two-day course.

### ***🧠 Day 1, Morning - Build the Windows Kernel Lab***

The first step toward a kernel rootkit is being able to build a driver and see it run under a debugger. Students establish that control in a Windows target before touching the more aggressive techniques. As they follow the driver from user-mode communication into kernel execution, the objects and protections that matter to the rest of the course become something they can inspect rather than memorise.

- Prepare the **Windows development and target VMs**, **WDK** and two-machine **WinDbg** setup.
- Review driver lifecycle, user/kernel mode, kernel objects, driver signing, DSE, PatchGuard, VBS/HVCI and the **Microsoft vulnerable driver blocklist**.
- Build a minimal Windows driver and communicate with it through a simple **IRP/IOCTL** example.
- Compile, load and inspect that first component in the target VM.
- Review the rootkit techniques and BYOVD exploits that students will work through during the remaining blocks.

> **Morning outcome:** a working Windows driver-build and kernel-debug lab, with the first kernel component running.

### ***🛠️ Day 1, Afternoon - Compile Malicious Techniques and a Full Rootkit***

The afternoon turns that small driver into a set of offensive capabilities. Students work with compact examples first, so they can see the effect of a change to process visibility, filtering, callbacks or network behaviour in the target VM. They then carry that understanding into a full Windows rootkit and make their own modification to the project.

- Compile isolated Windows examples covering **IRP/IOCTL communication, DKOM, minifilters and legacy file system filters, callback removal, keyboard filtering/keylogging, WFP, NDIS and WSK**.
- Modify selected PoCs and observe how they affect process, file, driver or network behaviour in the target VM.
- Compile and modify a complete **Windows rootkit** from the course material or a selected public reference project, with a brief comparison to Linux LKM, ftrace and eBPF examples.
- Use **WinDbg** to reproduce one of the compiled techniques manually in the running kernel.

> **Afternoon outcome:** several compiled rootkit techniques and a modified full Windows rootkit running in the lab.

### ***⚔️ Day 2, Morning - BYOVD Exploitation and Kernel Debugging***

A rootkit that works in a lab still needs a way past the protections on its intended target. This morning uses vulnerable signed drivers to explore that deployment problem and the wider kernel access these drivers can expose, including protection bypass and EDR-killer techniques. Students also revisit code from Day 1 in WinDbg, perform the technique against live kernel state and script the same operation before comparing it with the driver implementation.

- Study signed vulnerable-driver CVEs from the course's **2020-2026 research set**, the kernel access each exposes and how selected cases support protection bypass, unsigned rootkit loading or EDR-killer research.
- Reproduce the guided **BYOVD** exercise in the isolated Windows target and examine the selected kernel-protection bypass and EDR-killer capability demonstrated by the lab.
- Use **WinDbg scripting** to reproduce a technique compiled on Day 1, such as DKOM or token abuse for privilege escalation: first inspect and perform it manually in the debugger, then automate it with a script and compare both approaches with the driver code.

> **Morning outcome:** a working vulnerable-driver exercise and a practical kernel-debugging and scripting workflow.

### ***🚀 Day 2, Afternoon - Combine the Exploit and the Modified Rootkit***

The final block answers the question the first day left open: how does the rootkit reach a protected Windows kernel? Students connect their modified project to the selected vulnerable-driver scenario and watch the result in the target VM. That gives the class a concrete chain to discuss when considering authorised Red Team use, and a starting point for extending the tooling after the course.

- Compile and run the complete rootkit with the student's modification.
- Combine the selected **BYOVD lab** with the course's rootkit deployment scenario.
- Use WinDbg to follow the relevant component and verify what the combined exercise does.
- Discuss how to scope and present a **kernel-focused Red Team service**, and which Linux projects are useful for the next stage of research.
- Introduce the **alumni platform and CBRD route**: students can extend their kernel tooling toward a complete boot-and-kernel project, show us their work for technical review and earn a certification when they demonstrate what they have built. We want them to use the knowledge gained in the course to create their own malware and research, and, when they can share it publicly, to publish their work or present it at a security conference. Private review is available for those who cannot disclose their projects.

> **Afternoon outcome:** a modified complete rootkit running alongside the selected exploitation/deployment exercise in the Windows lab.



---
---
---



<div id='ToC_2DayBootkits'/>

## ***🥾 2-Day Programme - UEFI Bootkit Development and Deployment***

The two-day bootkit course follows a similar progression through **UEFI and the boot process**. Students prepare a firmware and Secure Boot lab, compile malicious UEFI technique PoCs and modify a complete bootkit. On the second day, a vulnerable-UEFI-application exercise shows how the malware can be deployed in the prepared target. Our Windows and Linux projects are used alongside selected public research; full kernel-rootkit development is covered in the other formats.

### ***🧠 Day 1, Morning - Build the UEFI and Secure Boot Lab***

This course starts at the earliest code students can control in the boot process. They build a UEFI lab, follow the path toward Windows and look at the Linux stages that offer useful comparisons. Compiling a minimal application makes the firmware environment tangible; the same workflow will soon carry code that changes what happens during startup.

- Prepare **EDK II**, **QEMU/OVMF**, the Secure Boot research configuration and **GDB** for UEFI debugging.
- Trace the **EFI System Partition (ESP)** and the Windows path through bootmgfw.efi, winload.efi and ntoskrnl.exe; compare the lab's Linux path through shimx64.efi, grubx64.efi, vmlinuz and the decompressed kernel (vmlinux), including module-signature checks.
- Review UEFI applications and drivers, Boot/Runtime Services, Secure Boot signing and DBX revocation.
- Compile and run a minimal **UEFI application** as the starting point for bootkit development.
- Review the UEFI technique examples and BYOVUA exercise that students will work through during the remaining blocks.

> **Morning outcome:** a working UEFI development and debugging environment, with students able to follow the boot path they will modify.

### ***🛠️ Day 1, Afternoon - Compile UEFI PoCs and Modify a Bootkit***

The first afternoon is where UEFI development becomes bootkit development. Students try individual ways to intercept services, reach the disk or interact with the boot chain, then locate the corresponding behaviour in a full project. Changing and rebuilding that project shows how small firmware techniques combine into an implant, and prepares them to ask how it could execute when Secure Boot is enabled.

- Compile malicious **UEFI application and driver PoCs** for Boot Services and Runtime Services hooking, UEFI networking, disk access/ESP writes and initial boot-chain interception.
- Reverse engineer the selected boot binaries and use the supplied **signature tools** to locate the functions the reference projects hook or patch.
- Change a UEFI PoC and inspect its execution with **QEMU/OVMF and GDB**.
- Compile a complete **Windows or Linux UEFI bootkit**, locate a selected technique in its source and modify that component.
- Use the Secure Boot lab to observe signing and verification behaviour that will matter in the next day's exploitation exercise.

> **Afternoon outcome:** several compiled UEFI techniques and a modified component in a complete bootkit project.

### ***⚔️ Day 2, Morning - BYOVUA and Secure Boot Bypass Exploitation***

With the bootkit built, students turn to the signed UEFI applications that can provide a way to run it on a protected target. They study selected cases from our research, exploit one in the prepared lab and follow how the vulnerability changes what can execute during boot. We also examine why a valid signature does not make the code inside an application safe: a signed recovery tool or firmware utility may contain a vulnerable custom PE loader or a pointer-corruption flaw that can be abused to bypass Secure Boot.

- Study signed vulnerable UEFI applications and CVEs from roughly **2020-2026**, including custom PE loaders, signed UEFI shells and vulnerable recovery components. We provide exploits for selected cases and additional targets for independent research.
- Compare **leaked signing keys, NVRAM variable-shadowing attacks and BitLocker-related boot scenarios** with the selected Secure Boot bypass lab.
- Reproduce the guided **BYOVUA exploitation exercise** with the supplied vulnerable component and exploit.
- Inspect the relevant UEFI behaviour in the debugger and connect the result to the bootkit modified on Day 1.

> **Morning outcome:** a working guided Secure Boot bypass lab result and an understanding of its role in the bootkit deployment path.

### ***🚀 Day 2, Afternoon - Combine the Bypass and the Bootkit***

The last afternoon joins the vulnerability and the malware in the same boot-chain scenario. Students run their modified bootkit through the selected bypass and follow the transition into its own code, so the exploit has a visible purpose beyond a successful proof of concept. With that path working, we discuss where the capability fits in an authorised Red Team or firmware assessment and how students can develop it further after the course.

- Compile and test the full bootkit with the student's modification.
- Combine the selected **BYOVUA exercise** with the course's bootkit deployment scenario.
- Follow the relevant boot stages with firmware debugging and the lab's logs.
- Discuss how to plan and present a **boot-level Red Team or firmware-assessment service**.
- Introduce the **alumni platform and CBRD route**: students can extend their UEFI tooling toward a complete boot-and-kernel project, show us their work for technical review and earn a certification when they demonstrate what they have built. We want them to use the knowledge gained in the course to develop their own bootkits and original research, and, when they can share it publicly, to publish their work or present it at a security conference. Private review is available for those who cannot disclose their projects.

> **Afternoon outcome:** a modified complete bootkit running alongside the selected exploitation/deployment exercise in the UEFI lab.



---
---
---



<div id='ToC_Certification'/>

## ***🏆 Certification and the Work That Comes After Training***

Everyone who completes the training receives a **certificate of completion** for the format they attended. That recognises the work done in class: building and modifying malware projects, following the exploit labs and understanding how the techniques fit together. For students who want to carry that work further, we also offer an optional route to become a **Certified Bootkit and Rootkit Developer (CBRD)**. This is a separate, practical review of something you create after the course, when you have had time to make the techniques your own.

The labs give you a starting point for that project. You leave with complete bootkit and rootkit implementations, smaller examples, vulnerable components and exploits, so you can return to a technique that interested you and investigate it in greater depth. You might build a new component, substantially extend one of the frameworks, research and exploit a vulnerability, or create tools that help bring boot and kernel capabilities together. There is no need to have this finished during a two-, three- or four-day class. What we want to see later is your own development and reasoning, rather than the course material compiled again without meaningful changes.

If you attended one of the two-day specialisations, you can begin with the domain you studied and continue into the other after class. The CBRD review looks at how your work brings the boot and kernel sides together, so we are happy to discuss the scope with you while the project is taking shape. That conversation is part of why we give you access to the **alumni platform**: you can ask questions, show us the direction you are exploring and get feedback before you are ready for a demonstration.

When you feel the project is ready, **contact us through that platform** and tell us what you built, what you changed and how you tested it. We will arrange a technical review in which you demonstrate the result and explain the decisions behind it. The lab is agreed with you beforehand so it suits the capability being assessed; depending on the project, it might be a fully patched Windows 11 machine with CrowdStrike Falcon, disconnected from the internet, with your tool brought on a USB drive. We want to understand the implementation as well as see it run. If a part needs more work, we will explain what we would like you to develop or test further, and you can return with the improved project. **There is no single-attempt exam.**

We also hope that people who can share their work will **publish it or present it at a security conference**. A new exploit, an original bootkit or rootkit technique, or a substantial extension of a project can give other researchers a way to learn from what you discovered. Some students, however, cannot disclose this kind of work because of their job, a client commitment or their personal circumstances. **Public disclosure is encouraged, never required for CBRD**; we can review both the project and its demonstration privately.

The original challenge suggested returning with your work within a year, which gives you a useful target without turning research into a race. If the project needs longer, speak to us and we can arrange a review **after a year as well**. There is no additional assessment fee, and we will confirm the practical conditions and scope with you before the review. In the meantime, the alumni group remains open for questions and discussion with us and other students. You also keep **lifetime access to new training materials and updates** that we make available to alumni, including free demonstrations or classes when we have new research to explore together.


---
---
---



<div id='ToC_Resources'/>

## ***📚 Resources***

You can study this subject without attending the training. We have made the research and projects below publicly available because we know that not everyone can travel to a conference or pay for a private course. We also know what it is like to start with scattered references and spend years working out how the pieces fit together. Publishing our code, papers, tools and book is our way of giving other researchers a better starting point.

The training brings that work into a concentrated, guided programme for people and teams who want to learn directly from us. If that is not possible for you right now, the material is still here: you can read the book, build and modify the projects, study the exploits and use them as a foundation for your own research. The **digital edition of our book is free**, and proceeds from the printed edition are [donated to CURE Epilepsy](https://github.com/TheMalwareGuardian/Book-Bootkits-and-Rootkits-Development-Infecting-The-Boot-to-Own-the-Kernel). We want the knowledge to remain accessible whether or not you ever take the course.

You can find the projects below and explore the wider collection at [github.com/TheMalwareGuardian](https://github.com/TheMalwareGuardian).

---

<div id='ToC_Resources_ResearchPapers'/>

### ***📖 Book & Research Papers***

| Resource | Link |
|:---------|:-----|
| ***UEFI Bootkits and Kernel-Mode Rootkits Development - Infecting the Boot to Own the Kernel*** | [Book](https://github.com/TheMalwareGuardian/Book-Bootkits-and-Rootkits-Development-Infecting-The-Boot-to-Own-the-Kernel) |
| ***Designing and Implementing UEFI Bootkits to Hijack the Boot Process and Subvert Kernel Integrity on Windows and Linux*** | [Paper](https://github.com/TheMalwareGuardian/Paper-UEFI-Bootkit-Development-Windows-Linux) |
| ***Exploiting UEFI Attack Surfaces to Bypass Secure Boot and Subvert Kernel Integrity in Windows and Linux*** | [Paper](https://github.com/TheMalwareGuardian/Paper-UEFI-Bootchain-Exploitation-Windows-Linux) |
| ***UEFI Recovery Bootloaders Under The Microscope: Attack Surfaces in Trusted Pre-OS Recovery Environments*** | [Paper](https://github.com/TheMalwareGuardian/Paper-UEFI-Recovery-Bootloaders-Under-The-Microscope) |

---

<div id='ToC_Resources_Bootkits'/>

### ***🥷 Bootkits & Rootkits***

| Project  | Link |
|:--------|:-----|
| ***Awesome Bootkits & Rootkits Development*** | [Awesome](https://github.com/TheMalwareGuardian/Awesome-Bootkits-Rootkits-Development) |
| ***Abyss - Windows UEFI Bootkit Framework***  | [Malware](https://github.com/TheMalwareGuardian/Abyss) |
| ***Antarctic - Linux UEFI Bootkit Framework*** | [Malware](https://github.com/TheMalwareGuardian/Antarctic) |
| ***Maelstrom - APT Tradecraft (From UEFI Bootkit to Kernel Ransomware)*** | [Malware](https://github.com/TheMalwareGuardian/Maelstrom-APT-Tradecraft-From-UEFI-Bootkit-To-Kernel-Ransomware) |
| ***Benthic - Windows Kernel Rootkit*** | [Malware](https://github.com/TheMalwareGuardian/Benthic) |
| ***Gillyweed - Linux LKM Rootkit*** | [Malware](https://github.com/TheMalwareGuardian/Gillyweed) |
| ***Liminalis - Linux eBPF Rootkit*** | [Malware](https://github.com/TheMalwareGuardian/Liminalis) |

---

<div id='ToC_Resources_UEFIExploitation'/>

### ***🥾 UEFI Vulnerability Research***

| Project | Link |
|:--------|:-----|
| ***Awesome Bring Your Own Vulnerable UEFI Application*** | [Awesome](https://github.com/TheMalwareGuardian/Awesome-Bring-Your-Own-Vulnerable-UEFI-Application) |
| ***UEFI Vulnerability Research and Exploit Development*** | [Vulnerabilities (CVEs)](https://github.com/TheMalwareGuardian/UEFI-Vulnerability-Research-and-Exploit-Development) |
| **Behemoth - Hunting UEFI Firmware Vulnerabilities Across the Boot Chain** | [Framework](https://github.com/TheMalwareGuardian/Behemoth) |
| ***Vulnerable UEFI Application for CVE Exploitation (VUACE)*** | [Vulnerable by Design](https://github.com/TheMalwareGuardian/Vulnerable-UEFI-Application-for-CVE-Exploitation) |
| ***Debugging UEFI Applications for Vulnerability Research and Malware Analysis*** | [Repository](https://github.com/TheMalwareGuardian/Debugging-UEFI-Applications-for-Vulnerability-Research-and-Malware-Analysis) |
| ***Exploitation Technique - UEFI Secure Boot Bypass via gSecurity2 Corruption*** | [Technique](https://github.com/TheMalwareGuardian/Exploitation-Technique-UEFI-SecureBoot-Bypass-gSecurity2-Corruption) |
| ***Exploitation Technique - UEFI NVRAM Variable Shadowing*** | [Technique](https://github.com/TheMalwareGuardian/Exploitation-Technique-UEFI-NVRAM-Variable-Shadowing) |

---

<div id='ToC_Resources_Environment'/>

### ***🛠️ Development Environment***

| Project | Link |
|:--------|:-----|
| ***Bootkits & Rootkits Development Environment*** | [Setup](https://github.com/TheMalwareGuardian/Bootkits-Rootkits-Development-Environment) |
| ***QEMU UEFI Research Environment*** | [Lab](https://github.com/TheMalwareGuardian/QEMU-UEFI-Research-Environment) |
| ***VMware Workstation Secure Boot Custom Keys*** | [Lab](https://github.com/TheMalwareGuardian/VMware-Secure-Boot-Custom-Keys) |
| ***UEFI Firmware Analysis*** | [Analysis](https://github.com/TheMalwareGuardian/UEFI-Firmware-Analysis) |

---

<div id='ToC_Resources_Starter'/>

### ***🧰 Starter Packs***

| Project | Link |
|:--------|:-----|
| ***Bootkits & Rootkits Timeline*** | [Timeline](https://github.com/TheMalwareGuardian/Bootkits-Rootkits-Timeline) |
| ***Bootkits Development Starter Pack*** | [Starter](https://github.com/TheMalwareGuardian/Bootkits-Development-Starter-Pack) |
| ***Rootkits Development Starter Pack*** | [Starter](https://github.com/TheMalwareGuardian/Rootkits-Development-Starter-Pack) |



---
---
---



<div id='ToC_ConferenceTalks'/>

## ***🎤 Conference Talks***

| Event | Talk | Year | Presentation | Video |
|:------|:-----|:----:|:------------:|:-----:|
| Black Hat Europe | Breaking Linux Boot Trust: A UEFI Bootkit Across Shim, GRUB, and the Kernel | 2026 | [📄 Slides](https://github.com/TheMalwareGuardian/Antarctic/blob/main/Cybersecurity%20Conferences/BlackHat%20Europe%202026/Presentation/Presentation_2026_BlackHat_Europe_Bootkit_Antarctic_V1.pdf) | [▶️ Video](https://attend.blackhatevents.virtual.informatech.com/event/black-hat-europe-2026/planning/UGxhbm5pbmdfNDcyNTM5NQ==) |
| hardwear.io Netherlands | Behemoth: Hunting UEFI Firmware Vulnerabilities Across the Boot Chain | 2026 | [📄 Slides](https://github.com/TheMalwareGuardian/Behemoth/blob/main/Cybersecurity%20Conferences/2026%20Hardwear%20NL/Presentation/Presentation_2026_HardwearNL_Behemoth_Hunting_UEFI.pdf) | - |
| BSides Las Vegas | Breaking the Modern Boot Chain on Windows and Linux: Exploiting UEFI Internals | 2026 | [📄 Slides](https://github.com/TheMalwareGuardian/Antarctic/blob/main/Cybersecurity%20Conferences/BSidesLV%202026/Presentation/Presentation_2026_BSidesLV_Infecting_UEFI.pdf) | [▶️ Video](https://www.youtube.com/live/tzdVnYZYvcM?t=25820) |
| Off By One Security | Building the First Public Linux UEFI Bootkit Framework | 2026 | [📄 Slides](https://github.com/TheMalwareGuardian/Antarctic/blob/main/Cybersecurity%20Conferences/Off%20By%20One%20Security/Presentation/Presentation_2026_OffByOneSecurity_Bootkit_Antarctic.pdf) | [▶️ Video](https://www.youtube.com/watch?v=0_0h74zZJ-8) |
| DEF CON 33 - Main Stage | Infecting the Boot to Own the Kernel: Bootkits and Rootkits Development | 2025 | [📄 Slides](https://github.com/TheMalwareGuardian/Abyss/blob/main/03%20Cybersecurity%20Conferences/DEFCON%2033/Presentation/Presentation_2025_DEFCON_33_Bootkit_Abyss.pdf) | [▶️ Video](https://www.youtube.com/watch?v=iS0XJVyxA3M) |
| DEF CON 34 - La Villa Hacker | Bootkits Forever: Emulating Modern APTs from UEFI to the Kernel | 2026 | [📄 Slides](https://github.com/TheMalwareGuardian/Maelstrom-APT-Tradecraft-From-UEFI-Bootkit-To-Kernel-Ransomware/blob/main/01%20Cybersecurity%20Conferences/DEF%20CON%2034%20La%20Villa%20Hacker/Presentation/Presentation2026_DEF_CON_34_APTEmulation.pdf) | - |
| DEF CON Group DCG-518 | The Path That Leads to Your First CVE | 2026 | [📄 Slides](https://github.com/TheMalwareGuardian/The-Path-That-Leads-to-Your-First-CVE/blob/main/02%20Cybersecurity%20Conferences/2026%20DCG518%20Defcon%20Group/Presentation/The_Path_That_Leads_to_Your_First_CVE_v01.pdf) | No public recording |
| DEF CON Group DCG-862 | The Path That Leads to Your First CVE | 2026 | [📄 Slides](https://github.com/TheMalwareGuardian/The-Path-That-Leads-to-Your-First-CVE/blob/main/02%20Cybersecurity%20Conferences/2026%20DCG862%20Defcon%20Group/Presentation/The_Path_That_Leads_to_Your_First_CVE_v02.pdf) | No public recording |
| RootedCON Madrid | Bootkits Forever: Replicating APT Techniques in Red Team Exercises | 2026 | [📄 Slides](https://github.com/TheMalwareGuardian/Maelstrom-APT-Tradecraft-From-UEFI-Bootkit-To-Kernel-Ransomware/blob/main/01%20Cybersecurity%20Conferences/2026%20RootedCON%20Madrid/Presentation/Presentation_2026_RootedCON_Madrid_APT_Emulation.pdf) | No public recording |
| Off By One Security - Part I | UEFI Bootkits and Kernel-Mode Rootkits Development | 2025 | [📄 Slides](https://github.com/TheMalwareGuardian/Off-By-One-Security-Masterclass/blob/main/Presentation/Presentation_2025_Off_By_One_Security_Bootkit_Abyss_Rootkit_Benthic_Part1.pdf) | [▶️ Video](https://www.youtube.com/watch?v=oa2i7JsGOHo) · [Alternative](https://www.youtube.com/watch?v=YQtngIlPi4Y) |
| Off By One Security - Part II | Emulating APTs: Building and Deploying Bootkits & Rootkits | 2025 | [📄 Slides](https://github.com/TheMalwareGuardian/Off-By-One-Security-Masterclass/blob/main/Presentation/Presentation_2025_Off_By_One_Security_Bootkit_Abyss_Rootkit_Benthic_Part2.pdf) | [▶️ Video](https://www.youtube.com/watch?v=8Uw6Tq4rw2s) · [Alternative](https://www.youtube.com/watch?v=Z8bUlTcCSuY) |
| RootedCON Madrid | From Deep Within the Kernel: How to Build an Invisible Rootkit on Windows | 2025 | [📄 Slides](https://github.com/TheMalwareGuardian/Benthic/blob/main/03%20Cybersecurity%20Conferences/2025%20RootedCON%20Madrid/Presentation/Presentation_2025_RootedCON_Madrid_Rootkit_Benthic.pdf) | [▶️ Video](https://www.youtube.com/watch?v=W7jj1e30ADU) |
| INCIBE Emprende | From Deep Within the Kernel: How to Build an Invisible Rootkit on Windows | 2025 | [📄 Slides](https://github.com/TheMalwareGuardian/Benthic/blob/main/03%20Cybersecurity%20Conferences/2025%20INCIBE%20Emprende/Presentation/PPT_KitDifusionINCIBEEmprende.pdf) | [▶️ Video](https://www.youtube.com/watch?v=VnwwqzPJOlQ&t=3720s) |
| ViCONgal | From Deep Within the Kernel: How to Build an Invisible Rootkit on Windows | 2025 | [📄 Slides](https://github.com/TheMalwareGuardian/Benthic/blob/main/03%20Cybersecurity%20Conferences/2025%20ViCONgal/Presentation/Presentation_2025_ViCONgal_Rootkit_Benthic.pdf) | No public recording |
| RootedCON Madrid | At the Roots of Evil: A Deep Dive into UEFI Bootkit Development | 2024 | [📄 Slides](https://github.com/TheMalwareGuardian/Abyss/blob/main/03%20Cybersecurity%20Conferences/2024%20RootedCON%20Madrid/Presentation/Presentation_2024_RootedCON_Madrid_Bootkit_Abismo.pdf) | [▶️ Video](https://www.youtube.com/watch?v=NfhVqgiJSs4) |
| ViCONgal | The New Era of Bootkits: Persistence and Evasion from the Core | 2024 | [📄 Slides](https://github.com/TheMalwareGuardian/Abyss/blob/main/03%20Cybersecurity%20Conferences/2024%20ViCONgal/Presentation/Presentation_2025_ViCONgal_Bootkit_Abismo.pdf) | [▶️ Video](https://www.youtube.com/watch?v=cDqh6LMlja4) |
| CiberEmprende | Smart Offense: Launching Cyberattacks with Generative AI | 2024 | [📄 Slides](https://github.com/TheMalwareGuardian/AIPentestCopilot/blob/main/Cybersecurity%20Conferences/CiberEmprende%202024/Presentation/AIPentesteCopilotPresentationCiberEmprende2024.pdf) | [▶️ Video](https://www.youtube.com/watch?v=HRDI0aIb_ag&t=9302s) |
| Cybersecurity Day | Exploring Advanced Threats Between Boot and Kernel: Bootkits and Rootkits | 2024 | [📄 Slides](https://github.com/TheMalwareGuardian/Abyss/blob/main/03%20Cybersecurity%20Conferences/2024%20Cybersecurity%20Day/Presentation/Presentation_Official_2024_Cybersecurity_Day_Bootkit_Abismo.pdf) | [▶️ Video](https://www.youtube.com/watch?v=D42curt8Xts&t=11121s) |



---
---
---



<div id='ToC_WhoWeAre'/>

## ***👥 Who We Are***

**Below Zero Labs** is a low-level security research and training entity focused on the most advanced offensive techniques that exist: UEFI bootkits, kernel-mode rootkits, and firmware/kernel exploitation.

Our journey started in 2022 with spyware and honeypot development for threat detection. It evolved into firmware-level offensive research, producing the first open-source UEFI bootkit for Windows (Abyss), the first open-source UEFI bootkit framework for Linux (Antarctic), kernel rootkits for both platforms (Benthic, Gillyweed, Liminalis), and a comprehensive body of research spanning exploitation techniques, vulnerability discovery, and coordinated disclosures.

We built everything. We documented everything. We released everything. Now we teach it.

**Alejandro Vázquez Vázquez** - Firmware Security Researcher. Creator of Abyss, Antarctic, Benthic, and the UEFI vulnerability research framework Behemoth. Author of *UEFI Bootkits and Kernel-Mode Rootkits Development*. Speaker at DEF CON, Black Hat, Hardwear, BSides, Off By One Security and RootedCON. Offensive security researcher specializing in UEFI firmware exploitation, bootkit development, and vulnerability research.

**María San José** - Cybersecurity Operations Officer serving in a military force, where she investigates vulnerabilities and malware. Co-creator of bootkit and rootkit research projects and co-author of *UEFI Bootkits and Kernel-Mode Rootkits Development*. Speaker at DEF CON. Specializes in malware analysis, reverse engineering, and APT threat research.

<br>

***

<p align="center">
	<a href="https://belowzerolabs.com">belowzerolabs.com</a>
	&nbsp;&nbsp;•&nbsp;&nbsp;
	<a href="https://themalwareguardian.com">themalwareguardian.com</a>
	&nbsp;&nbsp;•&nbsp;&nbsp;
	<a href="https://github.com/TheMalwareGuardian">github.com/TheMalwareGuardian</a>
</p>

<!--
> *"The expert in anything was once a beginner."* - Helen Hayes
-->
