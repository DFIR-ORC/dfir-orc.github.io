============
Architecture
============

.. _architecture-config-process:

Configuration Process
=====================

The **ultimate objective** of using DFIR ORC is to create a single binary file that orchestrates complex collection tasks on a system, optionally protect the result with encryption and, finally, upload them to a central collection point (SMB share, BITS server).

Compiling the source code for DFIR ORC yields three executables: ``OrcCapsule.exe``, ``DFIR-Orc_x86.exe`` and ``DFIR-Orc_x64.exe``.

In a second step, architecture specific binaries are embedded into ``OrcCapsule.exe`` which is then renamed as ``DFIR-ORC.exe``. At runrime, ``DFIR-ORC.exe`` detect the host environment and automatically execute the appropriate version.

The binary ``DFIR-ORC.exe`` is still an **unconfigured binary**. It contains the :doc:`embedded specific tools <embedded_tool_suite>` developed as part of this project.
However, as explained in :doc:`design_principles`, the framework is meant to build a single binary, embedding **external** tools and the whole
list of data to collect. The process of creating such a binary is called **configuring DFIR-ORC**. It results in a **configured binary**.

The configuration process takes as inputs:

* optionally, a set of external tools (from your own toolset, from Sysinternals, etc.),
* a :doc:`WolfLauncher configuration <wolf_config>` defining the collection commands to execute and their expected results,
* the configuration files needed for the tools (both external and from the pre-embedded suite) to run the commands listed in the WolfLauncher configuration file,
* an :doc:`Embed configuration <ToolEmbed>` to specify how the files listed above should be embedded in the resulting *configured binary*,

Once all these inputs are gathered, running the following :doc:`ToolEmbed <ToolEmbed>` command creates a configured binary:

.. code:: bat

    DFIR-Orc_x64.exe ToolEmbed /embed=c:\path\to\your\config\Embed.xml /out=DFIR-Orc.exe

Once the configured binary is created, it is ready for testing and, then, deployment.

To try it on a relevant set of configurations, please refer to the GitHub repository dedicated to configurations: https://github.com/dfir-orc/dfir-orc-config/.

.. _architecture-capsule:

The Capsule
-----------

OrcCapsule is a small loader with minimal runtime dependencies. It holds the per-platform DFIR-ORC binaries as resources and, when run, starts the most capable one for the host:

.. csv-table::
    :header: Host, Binary started
    :align: left
    :widths: auto

    "Windows 7 / Server 2008 R2 and later, 64-bit", ``x64``
    "Windows 7 / Server 2008 R2 and later, 32-bit", ``x86``
    "Windows 7 / Server 2008 R2 and later, ARM64", ``arm64`` (experimental)
    "Windows XP, Server 2003, Vista, Server 2008, 64-bit", ``x64-xp``
    "Windows XP, Server 2003, Vista, Server 2008, 32-bit", ``x86-xp``

When the capsule does not hold the binary for the host, it falls back on the next one of the list ``arm64``, ``x64``, ``x64-xp``, ``x86``, ``x86-xp``.
The default build packages ``x64-xp`` and ``x86-xp`` only.

The selected binary is extracted to a working directory whose access is restricted to the current user, Administrators and SYSTEM, and is deleted when it exits.
When the capsule embeds a WolfLauncher configuration and the command line does not name a tool, the binary runs ``WolfLauncher``.
The capsule options are described in :doc:`cli_options`.

The capsule also manages its own content with ``DFIR-ORC.exe capsule <command>``:

.. csv-table::
    :header: Command, Description
    :align: left
    :widths: auto

    "``add <path>[:<arch>] ... [--output <path>] [--force]``", "Add binaries, one per platform slot (``x64``, ``x86``, ``x64-xp``, ``x86-xp``, ``arm64``; detected when omitted)"
    "``get <arch> --output <path>``", Extract the binary of a platform
    ``info``, List the platforms present
    "``remove <arch> [--output <path>]``", Remove the binary of a platform
    "``execute [<arch>]``", Extract and run the binary of a platform
    "``resource list|get|set ...``", Manage other Win32 resources

For instance, the build script packages the binaries with:

.. code:: bat

    OrcCapsule.exe capsule add DFIR-ORC_x64.exe:x64 DFIR-ORC_x86.exe:x86 --output DFIR-ORC.exe --force

.. _architecture-tools-cli:

Tools Invoked Directly From Command-line
========================================

Above, we go over the configuration process. It should clarify the difference between the embedded tool suite,
present in both configured and unconfigured binaries, and the external tools which only configured binaries can embed.

In the embedded suite, some tools are basic, such as NTFSUtil or DD, others are more complex, like WolfLauncher.

Each tool is usable through the configured and unconfigured binaries.
For instance, :doc:`NTFSUtil <NTFSUtil>` can enumerate the file systems present on the live system, with the command:

.. code:: bat

    DFIR-Orc.exe NTFSUtil /enumlocs

:doc:`NTFSInfo <NTFSInfo>` lists the files and directories of an NTFS volume with the command:

.. code:: bat

    DFIR-Orc.exe NTFSInfo /out=%temp%\test.csv c:\

:doc:`GetThis <GetThis>` collects the system software hive with:

.. code:: bat

    DFIR-Orc.exe GetThis /nolimits /sample=SOFTWARE /out=%temp%\hive.7z c:\

Most tools can be configured for more advanced scenarios (like YARA rules, complex filters or search criteria) with XML configuration files.
The documentation for every embedded tool can be found :doc:`here <embedded_tool_suite>`.


.. _architecture-deployment-spe-conf:

Deployment-specific Configuration
=================================

Each DFIR ORC deployment requires its own set of parameters and settings suited to the targeted installed base (upload method, temporary folder, etc.).
To adapt a configured binary to these specifics, a :doc:`local configuration file <orc_local_config>` can be used.
Of course, :doc:`command-line options <cli_options>` also work.

All these configuration files and options are evaluated by a configured binary, ``DFIR-Orc.exe``, in the following order:

.. image:: _static/orc_configuration_input.svg

.. note:: Some execution parameters can be overridden at each step of the configuration. For instance, ``temporary`` (which specify the temporary working folder) can be defined in the WolfLauncher configuration, then overridden by the local configuration file and, finally, modified by a command-line switch.

.. _architecture-exec:

DFIR ORC Execution
==================

.. seealso:: :doc:`execution_footprint` details the processes created during a run, with their command lines.

As explained in :doc:`platforms`, most DFIR ORC collection tasks involving the NTFS Master File Table parser (NTFSInfo, GetThis) require administrative privilege to execute successfully.

.. warning:: Administrative privilege is always requested when DFIR ORC is executed. If absent, a UAC elevation prompt may be triggered depending on the system configuration.

As seen `above <#dfir-orc-configuration-process>`_, the first code to run when a configured binary runs is called the **Capsule**.
As 64-bit platform can run 32-bit code but not the other way around.


.. warning:: The execution sequence documented below corresponds to the usual configuration, such as the example set originally proposed in `the GitHub repository <https://github.com/dfir-orc/dfir-orc-config>`_. Fiddling with ``Embed.xml`` and :doc:`ToolEmbed` can change what happens.

The goal of a configured binary is to launch the architecture-appropriate DFIR ORC with the ``WolfLauncher`` argument. This argument launch an embedded tool, WolfLauncher, that is the command scheduler.

DFIR ORC on 32-bit Systems
---------------------------

On 32-bit systems, the configured binary is "native" to the architecture. Thus, the Capsule (here ``DFIR-Orc.exe``) will extract the embedded DFIR-ORC_x86.exe and execute it with the ``WolfLauncher`` command as shown in the figure below.
Depending on what is specified in the :doc:`WolfLauncher configuration file <wolf_config>`, it will then launch embedded tools and/or external tools to proceed with the data collection.

.. image:: _static/orc_execution_x86.svg

DFIR ORC on 64-bit Systems
---------------------------

On 64-bit systems the extraction of ``DFIR-Orc_x64.exe`` is required.
It is followed by the execution of ``DFIR-Orc_x64.exe WolfLauncher``.
Depending on what is specified in the :doc:`WolfLauncher configuration file <wolf_config>`, it will then launch embedded tools and/or external tools to proceed with the data collection.

.. image:: _static/orc_execution_x64.svg

DFIR ORC can look up and use resources from its parent and grandparent processes (i.e. the Capsule and/or WolfLauncher) without having to extract them.
This avoids unnecessary file extraction to disk and allows direct use of these resources from the children tasks.
