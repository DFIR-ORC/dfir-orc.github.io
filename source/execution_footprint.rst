.. _execution_footprint-ref:

=================================
What to Expect When DFIR ORC Runs
=================================

Launching a configured ``DFIR-Orc.exe`` does not start one process: it starts a small, predictable **family** of processes.
This page follows a run from the double-click to the last archive and shows, at each step, which processes appear, where their image files live and what their command lines look like.

It is written for:

* **operators**, who want to know what a normal run looks like before deploying on a whole installed base,
* **SOC analysts and EDR administrators**, who have to recognize a DFIR ORC run (and write the matching allow-list) when dozens of processes suddenly show up on a machine,
* **configuration authors**, who want to predict the command line produced by a ``<command>`` element.

.. note:: This page describes DFIR ORC **10.3.0 and later**, where a small loader, the :ref:`capsule <architecture-capsule>`, is the first code to run. It is the detailed companion of the :ref:`execution overview <architecture-exec>`. The examples are based on the `example configuration <https://github.com/dfir-orc/dfir-orc-config>`_: your own ``<command>`` elements decide what actually runs.

.. _execution_footprint-glance:

The Process Tree at a Glance
============================

On a 64-bit machine, a run of the example configuration started from ``C:\Tools`` looks like this:

.. code:: text

    cmd.exe                                    the shell you typed in (or a scheduled task, a GPO script, an EDR agent...)
    └── DFIR-Orc.exe                           1. the capsule: picks and extracts the right binary, then waits
        └── DFIR-Orc_x64.exe WolfLauncher      2. the runner: reads the configuration, schedules the commands
            ├── DFIR-Orc_x64.exe NTFSInfo ...  3. embedded tools: the same image file, one process per command
            ├── DFIR-Orc_x64.exe GetThis ...
            ├── DFIR-Orc_x64.exe USNInfo ...
            ├── autorunsc.exe ...              4. external tools extracted from the capsule resources
            ├── ipconfig.exe /displaydns       5. programs already present on the system
            └── powershell.exe ...

Three generations, three roles:

..  csv-table::
    :header: Generation, Process, Image location, Lifetime
    :align: left
    :widths: auto

    Capsule, ``DFIR-Orc.exe``, Wherever you put it, The whole run: it waits for the runner and returns its exit code
    Runner, ``DFIR-Orc_<Arch>.exe WolfLauncher``, The safe temporary directory, The whole run
    Commands, "Embedded tools, external tools, system programs", "The safe temporary directory, or the system directories", From a few milliseconds to several hours each

Everything else on this page is a zoom on one of these three generations.

.. _execution_footprint-capsule:

Step 1: the Capsule
===================

The file you deploy is the capsule. It is a small 32-bit loader which carries, as resources, one DFIR ORC binary per supported platform together with the configuration and the external tools added by :doc:`ToolEmbed <ToolEmbed>`.
Its command line is simply the one you typed:

.. code:: bat

    C:\Tools\DFIR-Orc.exe /key=ORC_General /out=D:\Collect

Before starting anything, the capsule prepares the ground.

It Asks for Administrative Privilege
------------------------------------

DFIR ORC binaries require administrative privilege (see :doc:`platforms`), and the capsule is stamped with the same requirement when it is packaged.
Depending on the system configuration, a UAC elevation prompt may therefore be the very first visible effect of a run.

It Creates a Safe Temporary Directory
-------------------------------------

All the temporary files of the run live in a directory private to this run:

.. code:: text

    %TEMP%\WorkingTemp\<CapsulePid>.tmp\

* ``%TEMP%`` is the temporary directory of the account running DFIR ORC. The ``/TempDir=<TempFolder>`` :doc:`option <cli_options>` selects another base directory.
* ``<CapsulePid>`` is the process identifier of the capsule: two simultaneous runs never share a directory.
* The directory is created with a protected ACL: full control for the current user, the Administrators group and SYSTEM, nothing inherited.

The capsule then points ``%TEMP%`` and ``%TMP%`` to this directory for itself and, by inheritance, for **every process of the tree**. A tool writing its scratch files "in the temp directory" writes them there.

It Picks the Runner
-------------------

The capsule extracts into the safe temporary directory the binary best suited to the host. Its name is built from the name of the capsule:

..  csv-table::
    :header: Host, Runner extracted
    :align: left
    :widths: auto

    "64-bit Windows 7 / Server 2008 R2 and later", ``DFIR-Orc_x64.exe``
    "32-bit Windows 7 and later", ``DFIR-Orc_x86.exe``
    "64-bit Windows XP, Server 2003, Vista, Server 2008", ``DFIR-Orc_x64-xp.exe``
    "32-bit Windows XP, Server 2003, Vista, Server 2008", ``DFIR-Orc_x86-xp.exe``
    "ARM64 (experimental)", ``DFIR-Orc_arm64.exe``

If the capsule does not carry the preferred binary, it falls back to the next compatible one (for instance ``x86`` on a 64-bit host).

.. note:: Rename the capsule and the runner follows: ``Collect.exe`` extracts ``Collect_x64.exe``. Detection rules should rely on more than file names.

The runner file is opened in *delete-on-close* mode: it disappears from the disk as soon as the run is over, without any action scheduled for the next reboot.

.. _execution_footprint-network:

Special Case: Running From a Network Share
------------------------------------------

When the capsule is started from a UNC path or a mapped network drive, it first copies itself (and ``DFIR-Orc.xml``, the :doc:`local configuration file <orc_local_config>`, when one sits next to it) to the safe temporary directory, then restarts from there. A lost network connection can then no longer break the collection.
The tree gains one generation:

.. code:: text

    \\Server\Share\DFIR-Orc.exe /key=ORC_General
    └── %TEMP%\WorkingTemp\<Pid>.tmp\DFIR-Orc.exe "/key=ORC_General" "/safetemp=..." /norelocate
        └── DFIR-Orc_x64.exe WolfLauncher ...

The relocated copy receives the original arguments, each one between double quotes, followed by ``/safetemp`` and ``/norelocate``.
Use ``/NoRelocate`` yourself to keep the capsule running from the share (see the capsule options in :doc:`cli_options`).

.. _execution_footprint-runner:

Step 2: the Runner (WolfLauncher)
=================================

The capsule starts the runner with ``CreateProcess`` and waits for it. The command line of the runner is the command line of the capsule, with three additions:

.. code:: text

     WolfLauncher /key=ORC_General /out=D:\Collect /safetemp=C:\Users\Admin\AppData\Local\Temp\WorkingTemp\4816.tmp /capsule=0x1f4

..  csv-table::
    :header: Element, Origin, Meaning
    :align: left
    :widths: auto

    ``WolfLauncher``, Added by the capsule, "Selects the command scheduler. Added only when the capsule embeds a WolfLauncher configuration and no tool is named on the command line (no argument, or a first argument which is an option)."
    ``/key=... /out=...``, You, Your arguments are forwarded untouched. See :doc:`cli_options`.
    ``/safetemp=<Directory>``, Added by the capsule, The safe temporary directory created at step 1.
    ``/capsule=<Handle>``, Added by the capsule, "A handle (hexadecimal) on the capsule process. The runner uses it to identify and hash the capsule for the :doc:`outcome <outcome>` file."

.. note:: The command line of the runner starts with a space followed by the tool name, **not** with the path of the image. Process monitoring tools show the path in the *image* field and a *command line* field starting with ``WolfLauncher``.

Naming a tool yourself skips WolfLauncher altogether. ``DFIR-Orc.exe NTFSInfo /out=C:\Temp\C.csv C:\`` yields a two-process tree: the capsule, and ``DFIR-Orc_x64.exe`` with the command line ``NTFSInfo /out=C:\Temp\C.csv C:\ /safetemp=... /capsule=0x...`` (again, after a leading space).

Once started, WolfLauncher loads the :doc:`configuration <wolf_config>` embedded in the capsule, applies the :doc:`local configuration <orc_local_config>` and the command line, then processes the selected archives **one after the other**. For each archive, it runs up to ``concurrency`` commands at the same time.

Special Case: ``/nowait``
-------------------------

With ``/nowait``, the capsule inserts the command interpreter between itself and the runner, detached from the console:

.. code:: text

    DFIR-Orc.exe /nowait /key=ORC_General
    └── "C:\Windows\system32\cmd.exe" /Q /E:OFF /D /C "<SafeTemp>\DFIR-Orc_x64.exe  WolfLauncher /key=ORC_General /safetemp=... /capsule=0x..."
        └── DFIR-Orc_x64.exe WolfLauncher ...

.. _execution_footprint-commands:

Step 3: the Commands
====================

Here comes the crowd. Each :ref:`command element <wolf_config-command-element>` which passes its filters (``winver``, ``systemtype``, ``optional``, :ref:`/key selection <cli_options-keys>`...) becomes **one child process of the runner**.

How a Command Line Is Built
---------------------------

The rule is the same for every command:

.. code:: text

    "<ImagePath>" <Argument> <Argument> ...

* ``<ImagePath>`` comes from the ``run``, ``run32`` or ``run64`` attribute of the :ref:`execute element <wolf_config-execute-element>`. It is always enclosed in double quotes.
* Then, **in the order of the XML file**, every ``<argument>``, ``<input>`` and ``<output>`` element adds its piece:

  - ``<argument>`` is appended as is, after expansion of the environment variables (``%SystemDrive%`` becomes ``C:``),
  - ``<input>`` and ``<output>`` append their ``argument`` attribute, where ``{FileName}`` or ``{DirectoryName}`` is replaced by a full path in the safe temporary directory,
  - outputs with a ``StdOut``, ``StdErr`` or ``StdOutErr`` source add nothing: the runner captures the streams through pipes.

The three kinds of ``run`` reference give three kinds of processes.

Embedded Tools: ``self:#<Tool>``
--------------------------------

.. code:: xml

    <command keyword="NTFSInfo_Details_Current" queue="flush">
        <execute name="Orc.exe" run="self:#NTFSInfo" />
        <argument>* /shadows={00000000-0000-0000-0000-000000000000} /config=res:#NTFSInfo_Details.xml /log:console,level=critical,backtrace=critical</argument>
        <output name="NTFSInfo_details.7z" source="File" argument="/out={FileName}" />
        <output name="NTFSInfo_details.log" source="StdOutErr" />
        <output name="NTFSInfo_details.dev.log" source="File" argument="/log:file,output={FileName},level=info,backtrace=error" />
    </command>

The runner **executes its own image again**, with the tool name as first argument. No new file is written to disk:

.. code:: text

    "C:\Users\Admin\AppData\Local\Temp\WorkingTemp\4816.tmp\DFIR-Orc_x64.exe" NTFSInfo * /shadows={00000000-0000-0000-0000-000000000000} /config=res:#NTFSInfo_Details.xml /log:console,level=critical,backtrace=critical /out=C:\Users\Admin\AppData\Local\Temp\WorkingTemp\4816.tmp\NTFSInfo_details.7z /log:file,output=C:\Users\Admin\AppData\Local\Temp\WorkingTemp\4816.tmp\NTFSInfo_details.dev.log,level=info,backtrace=error

Two details are worth noticing:

* ``/config=res:#NTFSInfo_Details.xml`` is passed **literally**. The tool does not find this :doc:`resource <resources>` in its own image: it looks into the images of its parent and grandparent processes, and reads the configuration straight from the capsule. No configuration file is extracted.
* Expect many processes sharing the same image: with the example configuration, dozens of ``DFIR-Orc_x64.exe`` processes come and go during a run, a few at a time.

External Tools: ``7z:#<Archive>|<File>`` and ``res:#<Resource>``
----------------------------------------------------------------

.. code:: xml

    <command keyword="Autoruns">
        <execute name="autorunsc.exe" run="7z:#Tools|autorunsc.exe" />
        <argument>-accepteula -nobanner -c -h -s -t -a * *</argument>
        <output name="autoruns.csv" source="StdOut" />
        <output name="autoruns.log" source="StdErr" />
    </command>

The runner extracts the tool from the capsule resources to the safe temporary directory, under the name given by the ``name`` attribute, then executes it:

.. code:: text

    "C:\Users\Admin\AppData\Local\Temp\WorkingTemp\4816.tmp\autorunsc.exe" -accepteula -nobanner -c -h -s -t -a * *

These are the only executables, besides the runner, that DFIR ORC writes to disk. The extracted file is restricted to the Administrators group.

System Programs: a Plain Path
-----------------------------

.. code:: xml

    <command keyword="DNS_cache">
        <execute name="ipconfig.exe" run="%windir%\System32\ipconfig.exe" />
        <argument>/displaydns</argument>
        <output name="dns_cache.txt" source="StdOutErr" />
    </command>

Nothing is extracted, the program already installed on the system is executed:

.. code:: text

    "C:\Windows\System32\ipconfig.exe" /displaydns

The same goes for script interpreters. The following command of the example configuration combines a system program, an extracted input file and an output file:

.. code:: xml

    <command keyword="PersistenceSniper" winver="6.0+" timeout="10">
        <execute name="powershell" run="%SystemRoot%\System32\WindowsPowerShell\V1.0\powershell.exe" />
        <argument>-NonInteractive -WindowStyle Hidden -NoProfile</argument>
        <argument>Import-Module</argument>
        <input name="PersistenceSniper.psm1" source="7z:#Tools|PersistenceSniper.psm1" argument="{FileName}" />
        <argument>; Find-AllPersistence -Verbose | Export-Csv -NoTypeInformation -Encoding UTF8</argument>
        <output name="PersistenceSniper.csv" source="File" argument="-Path {FileName}" />
        <output name="PersistenceSniper.log" source="StdOutErr" />
    </command>

.. code:: text

    "C:\Windows\System32\WindowsPowerShell\V1.0\powershell.exe" -NonInteractive -WindowStyle Hidden -NoProfile Import-Module C:\Users\Admin\AppData\Local\Temp\WorkingTemp\4816.tmp\PersistenceSniper.psm1 ; Find-AllPersistence -Verbose | Export-Csv -NoTypeInformation -Encoding UTF8 -Path C:\Users\Admin\AppData\Local\Temp\WorkingTemp\4816.tmp\PersistenceSniper.csv

.. warning:: DFIR ORC only knows about the processes it creates. External tools and scripts may start processes of their own (a PowerShell command line calling ``logman.exe``, for instance). They stay inside the job described below, but their command lines are those chosen by the tool, not by DFIR ORC.

.. _execution_footprint-properties:

What All Command Processes Have in Common
=========================================

Whatever its kind, a command process is created by the runner with the same care:

..  csv-table::
    :header: Property, What to expect
    :align: left
    :widths: auto

    Parent, The runner (``DFIR-Orc_<Arch>.exe WolfLauncher``).
    Account, "The account of the runner, with the same elevated token."
    Window, "None. Windows are hidden and, as soon as an output stream is captured, no console is allocated."
    Standard streams, Redirected to pipes read by the runner when the command declares a ``StdOut``/``StdErr``/``StdOutErr`` output.
    Priority, "The priority of the runner: ``/priority`` applies to the whole tree. See :doc:`cli_options`."
    ``%TEMP%`` and ``%TMP%``, The safe temporary directory.
    Job object, "One per archive, named ``DFIR-ORC_<RunnerPid>_<ArchiveKeyword>``."

The **job object** deserves a word, as it is what keeps a collection under control:

* each process is created suspended, placed in the job of its archive, then resumed: it never runs outside the job,
* the limits of the ``restrictions`` element of the :doc:`WolfLauncher configuration <wolf_config>` (memory, CPU, elapsed time) are enforced by the job,
* the job is configured to kill its processes when it is closed: if the runner dies unexpectedly, its children do not survive it,
* when the runner itself is started inside a job (by a scheduled task or a remote administration agent), its children break away from that job whenever it is allowed.

When ``childdebug`` is enabled, the runner also attaches to each child **as a debugger** in order to write a minidump if the child crashes. This does not create any additional process, but tools inspecting the children will report them as being debugged.

.. _execution_footprint-after:

After the Last Command
======================

When the commands of an archive are over (or have been terminated on timeout), their output files are added to the archive and deleted from the safe temporary directory. Uploads are performed by the runner itself, without any helper process, with one exception:

* with a BITS upload, the transfer is carried out by the Windows **BITS service**. When the job completes, the service may run, on behalf of DFIR ORC and possibly after the runner has exited, a command of this form:

  .. code:: text

      "C:\Windows\system32\cmd.exe" /E:OFF /D /C bitsadmin /COMPLETE {<JobGuid>} && del "<Archive>"

  This ``cmd.exe`` is a child of the service host (``svchost.exe``), not of DFIR ORC.

Finally, the runner exits, the capsule closes the handle which keeps the runner file alive (the file is deleted), and returns the exit code of the runner to its caller.

.. _execution_footprint-cheat-sheet:

Cheat Sheet for Defenders
=========================

A DFIR ORC run is noisy by nature: raw volume access, dozens of short-lived processes, system utilities and Sysinternals tools launched in a row. The following invariants help telling a legitimate run from something else.

..  csv-table::
    :header: Observation, Expected for a DFIR ORC run
    :align: left
    :widths: auto

    Root of the tree, "A single capsule process, whose hash is the one of the binary you were issued."
    Image of the runner, "``<TempBase>\WorkingTemp\<CapsulePid>.tmp\<CapsuleName>_<Arch>.exe``, child of the capsule."
    Command line of the runner, "Begins with a space and ``WolfLauncher``, ends with ``/safetemp=... /capsule=0x...``."
    Embedded tools, "Same image as the runner, children of the runner, tool name as first argument (``NTFSInfo``, ``GetThis``, ``USNInfo``, ``FastFind``...)."
    External tools, "Image in the safe temporary directory, child of the runner."
    System programs, "Image in its usual system location, child of the runner, arguments listed in the configuration."
    Output paths in arguments, "Inside the safe temporary directory."
    Job objects, "Named ``DFIR-ORC_<RunnerPid>_<ArchiveKeyword>``."

.. warning:: None of these traits is a proof of legitimacy on its own: names and paths can be imitated. As stated in the :doc:`introduction <index>`, **always check the origin and integrity of the binary** which is at the root of the tree.

.. _execution_footprint-verify:

See It for Yourself
===================

There is no need to trust this page: DFIR ORC documents its own run.

* The :doc:`outcome <outcome>` file records, for the capsule, the runner and **every command**, the exact command line together with the process identifier, the exit code and the SHA1 of the executed image. It is the reference to compare with EDR telemetry.
* The :ref:`/Keys option <cli_options-keys>` lists the archives and the commands a binary would run, without running them.
* A process monitor, or process creation auditing (Security event 4688 with command line logging, Sysmon event 1), shows the tree as it unfolds.

To observe a short run, list the available keywords and select a single command:

.. code:: bat

    DFIR-Orc.exe /keys
    DFIR-Orc.exe /key=<Keyword> /out=%TEMP%\OrcTest
